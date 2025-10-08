## Capability checks

Capabilities are permissions that are assigned to WordPress users based on their role. For example, an administrator has more capabilities than a subscriber. Capability checks are used to ensure that users have the necessary permissions to perform certain actions on a website.

WordPress offers several built-in functions for checking capabilities, including current_user_can(), user_can(), and author_can(). These functions take a capability string as an argument and return a boolean value indicating whether the current user or the specified user has the capability.

Here are a few examples of how to use capability checks in WordPress:

<details>
<summary>Examples</summary>
Checking the capability of the current user:

```php
if (current_user_can('edit_posts')) {
  // Allow the user to edit posts
}
```

Checking the capability of a specific user:

```php
$user_id = 123;
if (user_can($user_id, 'publish_posts')) {
  // Allow the user to publish posts
}
```

</details>

It's important to use capability checks whenever a user is performing an action that requires elevated permissions.

**Note: Using a capability check by itself is not enough! An attacker could somehow trick an admin into clicking a malicious link; we should also check nonces to ensure the request came from the site.**

---

## Nonce checks

Nonces are a security feature that helps protect against Cross-Site Request Forgery (CSRF) attacks.

A CSRF attack occurs when a malicious website or script requests a website on behalf of a user who is currently authenticated on that website. The malicious website or script can send requests to the website that the user did not intend to send, potentially causing harm.

A nonce is a unique identifier that is generated each time a form is rendered or an action is performed on the website. The nonce is added to the form or request as a hidden field or parameter, and it is checked when the form or request is submitted. If the nonce is not present or does not match the expected value, the request is rejected.

<details>
<summary>Examples</summary>

WordPress provides several functions for generating and verifying nonces, including `wp_create_nonce()`, `wp_verify_nonce()`, and `wp_nonce_field()`.

These functions are easy to use and should be used whenever possible to protect against CSRF attacks. Here is an example of how to use nonces in a form submission: Create a nonce using wp_create_nonce():

```php
$nonce = wp_create_nonce('my-plugin-action');
```

Add the nonce to the form as a hidden field:

```php
<input type="hidden" name="my-plugin-nonce" value="<?php echo esc_attr($nonce); ?>">
```

When the form is submitted, verify the nonce using wp_verify_nonce():

```php
if (isset($_POST['my-plugin-nonce']) && wp_verify_nonce($_POST['my-plugin-nonce'], 'my-plugin-action')){
  // Process the form submission
}
```

</details>

**Note: Using a nonce by itself is not enough! An attacker could somehow get this value, so we should also check the permissions of the user trying to act (See Capability checks)**

---

## Sanitization and Validation

Sanitization and validation are important security practices that help protect against security vulnerabilities such as SQL injection, Cross-Site Scripting (XSS), and other types of attacks.

Sanitization refers to the process of cleaning up user input to remove any characters or data that could potentially be used to execute malicious code or perform unintended actions on the website.

Validation refers to the process of ensuring that user input meets certain criteria, such as a valid email address or a password that meets certain strength requirements.

<details>
<summary>Examples</summary>

WordPress provides many built-in functions for sanitizing and validating user input, including `sanitize_text_field()`, `sanitize_email()`, `sanitize_url()`, `sanitize_key()`, `sanitize_title()`, and `esc_sql()`.

Sanitizing a text field:

```php
$username = sanitize_text_field($_POST['username']);
```

Validating an email address:

```php
$email = $_POST['email'];
if (is_email($email)) {
  // Email address is valid
} else {
  // Email address is not valid
}
```

Sanitizing and validating a URL:

```php
$url = $_POST['url'];
$url = esc_url_raw($url);
if (filter_var($url, FILTER_VALIDATE_URL)) {
  // URL is valid
} else {
  // URL is not valid
}
```

</details>

---

## Escape Output

Escaping content refers to the process of encoding special characters in content to prevent them from being misinterpreted as HTML or other types of code. This is important for security reasons because if special characters are not properly escaped, it can lead to vulnerabilities such as cross-site scripting (XSS) attacks.

XSS attacks occur when an attacker is able to inject malicious code into a website that is then executed by a user's browser. This can result in the theft of sensitive information, such as login credentials or personal data, or the manipulation of website content.

To prevent XSS attacks and other types of security vulnerabilities, WordPress provides several functions for escaping content. These functions include:

1. esc_html(): This function encodes all HTML entities in content, including quotes, ampersands, and angle brackets. It is useful for escaping content that will be displayed as plain text on a website.
2. esc_attr(): This function encodes all HTML entities in content, as well as any characters that have special meaning in HTML attributes, such as quotes, apostrophes, and angle brackets. It is useful for escaping content that will be used as an HTML attribute value.
3. esc_js(): This function encodes all characters in content that have special meaning in JavaScript, such as quotes, apostrophes, and backslashes. It is useful for escaping content that will be used in JavaScript code.
4. esc_url(): This function encodes all characters in a URL that have special meaning, such as quotes, spaces, and angle brackets. It is useful for escaping content that will be used in a URL.

---

## File access

Preventing direct access to PHP files is an important security measure in web development, especially for files that contain sensitive information or perform critical functions. Here are some reasons why we might want to prevent direct access to a PHP file:

1. Protecting sensitive information: If a PHP file contains sensitive information such as database credentials or API keys, it is important to prevent direct access to the file to prevent unauthorized access to that information. If an attacker can access the file directly, they can potentially extract that sensitive information and use it for malicious purposes.
2. Preventing unauthorized actions: If a PHP file performs critical functions such as deleting or modifying data, it is important to prevent direct access to the file to prevent unauthorized actions. If an attacker can access the file directly, they can potentially execute those functions without proper authentication or authorization.
3. Avoiding information disclosure: If a PHP file contains information that should not be disclosed to the public, such as error messages or stack traces, it is important to prevent direct access to the file to avoid information disclosure. If an attacker can access the file directly, they can potentially extract that information and use it to further exploit vulnerabilities in the website or application.

If you add a new file to the codebase, ensure it has a security check as the very first PHP line to prevent direct access to that file.

```php
if (!defined('ABSPATH')) {
    exit; // Exit if accessed directly
}
```

---

## Class function visibility

Class function visibility is a feature in object-oriented programming languages that allows developers to specify which methods and properties of a class are accessible from outside the class. In PHP, there are three levels of visibility: public, protected, and private.

While class function visibility can be useful for organizing code and controlling access to class members, it can also introduce security vulnerabilities if not used correctly. Here are some potential security issues with class function visibility:

Exposing sensitive data: If a developer makes sensitive data or methods public, they can be accessed by any code that uses the class. This can lead to security vulnerabilities if the data or methods are not properly secured or validated.

To avoid these security issues, developers must carefully consider the visibility of methods and properties in their classes. They should make sure that sensitive data and functionality are not exposed to the outside world and that access is properly restricted to authorized code.

It's best to make everything private by default and only open it up if it's really needed.

For example:

A child class needs access, so make it protected.

The function needs to be called via a WordPress action or filter, making it public.

---