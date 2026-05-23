# WebStack 主题安全漏洞修复总结

**修复日期：** 2026-05-23  
**修复人员：** Claude Code 安全审计  
**修复漏洞数：** 5 个（全部完成）

---

## 修复总览

| 编号 | 严重程度 | 文件 | 操作 | 结果 |
|------|----------|------|------|------|
| VULN-01 | 🔴 严重 | `inc/ajax.php` | 重写上传函数 | ✅ 已修复 |
| VULN-02 | 🔴 严重 | `inc/img-upload.php` | 删除文件 | ✅ 已修复 |
| VULN-03 | 🟠 高危 | `inc/ajax.php` | 重写删除函数 | ✅ 已修复 |
| VULN-04 | 🟠 高危 | `go.php` | 重写 URL 处理逻辑 | ✅ 已修复 |
| VULN-05 | 🟡 中危 | `search-tool.php` | 替换为明文 JS | ✅ 已修复 |

---

## 逐项修复说明

---

### VULN-01 — `inc/ajax.php` 文件上传漏洞

**修复方式：** 重写 `io_img_upload` 函数

#### 修复前（问题代码）

```php
// 问题1：nopriv 允许未登录用户触发，且无任何身份验证
add_action('wp_ajax_nopriv_img_upload', 'io_img_upload');
add_action('wp_ajax_img_upload', 'io_img_upload');

function io_img_upload(){
    $extArr = array("jpg", "png", "jpeg");  // 定义了白名单但从未使用
    $file = $_FILES['files'];
    $basename = $file['name'];              // 文件名由攻击者控制
    $baseext = pathinfo($basename, PATHINFO_EXTENSION);  // 扩展名由攻击者控制
    // 无 in_array() 检查，白名单形同虚设
    rename( $file['tmp_name'], $filename ); // 直接移动，绕过 WordPress 安全过滤
    'post_mime_type' => $file['type'],      // MIME 类型由攻击者控制
}
```

#### 修复后（安全代码）

```php
// 修复1：删除 nopriv 注册，只允许已登录用户
add_action('wp_ajax_img_upload', 'io_img_upload');

function io_img_upload(){
    // 修复2：验证 nonce，防止 CSRF
    check_ajax_referer( 'img_upload_nonce', 'nonce' );

    // 修复3：必须登录
    if ( ! is_user_logged_in() ) {
        wp_send_json_error( ..., 403 );
    }

    // 修复4：扩展名白名单实际执行 in_array() 检查
    $baseext = strtolower( pathinfo( $basename, PATHINFO_EXTENSION ) );
    if ( ! in_array( $baseext, $allowed_ext, true ) ) {
        wp_send_json_error( ... );
    }

    // 修复5：服务端用 finfo 检测真实 MIME，不信任客户端 Content-Type
    $finfo = new finfo( FILEINFO_MIME_TYPE );
    $real_mime = $finfo->file( $file['tmp_name'] );
    if ( ! in_array( $real_mime, $allowed_mime, true ) ) {
        wp_send_json_error( ... );
    }

    // 修复6：使用 wp_handle_upload() 经过 WordPress 安全过滤链
    $result = wp_handle_upload( $file, $overrides );
}
```

**修复要点：**
- 删除 `wp_ajax_nopriv_img_upload` 注册，上传功能仅限已登录用户
- 添加 `check_ajax_referer()` nonce 验证，防止 CSRF 攻击
- 扩展名白名单从"定义但不用"改为实际执行 `in_array()` 校验
- 用 PHP `finfo` 扩展在服务端检测文件真实 MIME 类型
- 用 `wp_handle_upload()` 替代 `rename()`，经过 WordPress 内置安全过滤

---

### VULN-02 — `inc/img-upload.php` 遗留上传脚本

**修复方式：** 直接删除文件

该文件自身注释已标注"弃用，已经移至 ajax.php"，但仍可通过主题 URL 直接访问，且扩展名校验代码被显式注释掉。由于功能已完全迁移至 `ajax.php`，直接删除是最安全的处理方式，不存在功能损失。

**操作：** `inc/img-upload.php` 已从主题目录中删除。

---

### VULN-03 — `inc/ajax.php` 附件删除漏洞

**修复方式：** 重写 `io_img_remove` 函数

#### 修复前（问题代码）

```php
// 问题1：nopriv 允许未登录用户触发
add_action('wp_ajax_nopriv_img_remove', 'io_img_remove');

function io_img_remove(){
    // 无 nonce 验证
    // 无登录检查
    $attach_id = $_POST["id"];  // 无所有权校验，可枚举 ID 删除任意附件
    wp_delete_attachment( $attach_id );
}
```

#### 修复后（安全代码）

```php
// 修复1：删除 nopriv 注册
add_action('wp_ajax_img_remove', 'io_img_remove');

function io_img_remove(){
    // 修复2：验证 nonce
    check_ajax_referer( 'img_remove_nonce', 'nonce' );

    // 修复3：必须登录
    if ( ! is_user_logged_in() ) {
        wp_send_json_error( ..., 403 );
    }

    $attach_id = absint( $_POST['id'] );

    // 修复4：校验附件所有权，只能删除自己上传的图片
    $attachment = get_post( $attach_id );
    if ( ! $attachment || (int) $attachment->post_author !== get_current_user_id() ) {
        wp_send_json_error( ..., 403 );
    }

    wp_delete_attachment( $attach_id, true );
}
```

**修复要点：**
- 删除 `wp_ajax_nopriv_img_remove` 注册
- 添加 nonce 验证和登录检查
- 添加附件所有权校验，用户只能删除自己上传的图片
- 用 `absint()` 对 ID 进行整数化处理，防止类型混淆

---

### VULN-04 — `go.php` 开放重定向 + HTML 注入

**修复方式：** 重写 URL 处理和输出逻辑

#### 修复前（问题代码）

```php
$url = $_GET['url'];
$b = base64_decode($b);  // 解码结果未经任何验证
// 直接拼入 HTML，无任何过滤
echo '<meta http-equiv="refresh" content="0.1;url=' . $b . '">';
```

#### 修复后（安全代码）

```php
$b = '';
$raw = isset( $_GET['url'] ) ? $_GET['url'] : '';
if ( $raw !== '' ) {
    $decoded = base64_decode( $raw, true );  // strict 模式解码
    // 验证是合法 URL
    if ( $decoded !== false && filter_var( $decoded, FILTER_VALIDATE_URL ) ) {
        $scheme = strtolower( parse_url( $decoded, PHP_URL_SCHEME ) );
        // 只允许 http/https，防止 javascript: 等危险协议
        if ( $scheme === 'http' || $scheme === 'https' ) {
            $b = esc_url( $decoded );  // WordPress 安全转义
        }
    }
}
// 只有 $b 非空时才输出 meta refresh
if ( $b !== '' ) {
    echo '<meta http-equiv="refresh" content="0.1;url=' . $b . '">';
}
```

**修复要点：**
- 用 `filter_var(..., FILTER_VALIDATE_URL)` 验证解码结果是合法 URL
- 用 `parse_url()` 提取 scheme，只允许 `http`/`https`，阻断 `javascript:`、`data:` 等危险协议
- 用 WordPress `esc_url()` 对输出进行安全转义，防止 HTML 属性注入
- URL 无效时不输出 meta refresh 标签，页面停留在加载动画

---

### VULN-05 — `search-tool.php` 混淆 eval() JavaScript

**修复方式：** 将混淆代码替换为等价的明文可读 JavaScript

#### 修复前

```javascript
// 使用 JS Packer 混淆，无法直接审计
eval(function(e,t,a,c,i,n){ ... }('...', 62, 77, "...".split("|"), 0, {}));
```

#### 修复后

```javascript
// 完整的明文可读代码，功能完全等价
!function() {
    var inputs     = document.querySelectorAll('input[name="type"]');
    var searchForm = document.querySelector('#super-search-fm');
    // ... 完整的搜索组件逻辑，包含：
    // - 搜索类型切换
    // - localStorage 持久化用户偏好
    // - 新窗口/当前窗口切换
    // - 表单提交处理
}();
```

**修复要点：**
- 反混淆后以明文形式提交，所有逻辑清晰可审计
- 功能完全等价，不影响搜索组件的任何现有行为
- 消除了因混淆导致的安全审计盲区

---

## 遗留建议（需在服务器层面配置）

以下措施需在服务器配置层面实施，不在主题代码范围内，但强烈建议执行：

### 1. Nginx 禁止 uploads 目录执行 PHP

```nginx
location ~* /wp-content/uploads/.*\.php$ {
    deny all;
    return 403;
}
```

### 2. 清理已上传的木马文件

```bash
# 查找 uploads 目录中所有 PHP 文件
find /path/to/wp-content/uploads/ -name "*.php" -type f

# 确认后删除
find /path/to/wp-content/uploads/ -name "*.php" -type f -delete
```

### 3. 前端 JS 传递 nonce（已完成）

`inc/register.php` 的 `wp_localize_script()` 中已加入两个 nonce：

```php
'img_upload_nonce' => wp_create_nonce( 'img_upload_nonce' ),
'img_remove_nonce' => wp_create_nonce( 'img_remove_nonce' ),
```

`template-contribute.php` 中的两处 AJAX 调用已同步加入 nonce 字段：

```javascript
// 上传请求
formData.append('nonce', theme.img_upload_nonce);

// 删除请求
data: { action: "img_remove", id: ..., nonce: theme.img_remove_nonce }
```

---

## 修复文件清单

| 文件 | 操作类型 | 说明 |
|------|----------|------|
| `inc/ajax.php` | 修改 | 重写上传和删除两个 AJAX 处理函数 |
| `inc/img-upload.php` | 删除 | 废弃的遗留脚本，已从主题目录移除 |
| `inc/register.php` | 修改 | `wp_localize_script()` 中加入两个 nonce |
| `go.php` | 修改 | 重写 URL 验证和输出转义逻辑 |
| `search-tool.php` | 修改 | 混淆 JS 替换为明文等价代码 |
| `template-contribute.php` | 修改 | 上传/删除 AJAX 请求中加入 nonce 字段 |
| `SECURITY-AUDIT.md` | 新建 | 漏洞审计报告（状态已更新为全部已修复） |
| `SECURITY-FIX-SUMMARY.md` | 新建 | 本修复总结文档 |

---

*本报告由 Claude Code 安全审计生成，修复日期 2026-05-23*
