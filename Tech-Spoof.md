# Welcome To Chokun's Tech Stack Spoof
This Will Guide you on how to make a Technology Stack extension think you're running a software you don't actually have

## More Info
### ChokunPlayZ "cSetCookie" Func
This is REQUIRED for any PHP set cookie function
```php
function cSetCookie($name, $value)
{
    if (!isset($_COOKIE[$name])) {
        setcookie($name, $value, time() + (86400 * 30), "/");
    }
}
```

***

## Languages

**Most Languages Are inhareted from a Web Framework or Libaries, please use `Control+F` to find what you're looking for**

### Java
#### PHP:
```php
cSetCookie('JSESSIONID', '.');
```

***

## Web Frameworks

### Next.js
Both isn't required, just pick one
#### PHP
```php
header("X-Powered-By: Next.js");
```
#### JS
```js
var __NEXT_DATA__ = ""
```
---
### Laravel
#### PHP
```php
cSetCookie('laravel_session', 'PHP NO1');
```
---

### Codeignator
#### PHP
```php
cSetCookie('ci_session', 'PHP NO1');
```
---

### ASP.NET
#### PHP
```php
cSetCookie('ASP.NET_SessionId', 'DOTNETSUCKS');
```
---

### Ruby On Rails
#### JavaScript
```js
function ReactOnRails() {}
```
---
### Angular
#### JavaScript
```js
var ng = {
    coreTokens: "",
    probe: ""
}
```
---
### Meteor and MongoDB
#### JavaScript
```js
function Meteor() {}
```
***

## PaaS (Platform as a Service)

### Amazon AWS
#### PHP
```php
header("x-amz-err-code: 0");
```
---
### Firebase
#### PHP
```php
header("vary: x-fh-requested-host");
```
---
### Github Pages
#### PHP
```php
header("X-GitHub-Request-Id: 00");
```

***

## DevOps Platform

### Pantheon (PHP, Nginx, MariaDB, Fastly)
#### PHP
```php
header("x-pantheon-styx-hostname: sukmydick.chokunplayz.local");
```
---
### GitLab
#### PHP
```php
cSetCookie('_gitlab_session', '.');
```
---
### BitBucket
#### JavaScript
```js
function bitbucket() {}
```
---
## Issue Trackers, Monitoring

### Vigil (Rust/Docker)
#### HTML
```html
<p>
    <a href="http://github.com/valeriansaliou/vigil">Vigil</a>
</p>
```
---
### Jira
#### JavaScript
```js
var jira = {
   id: "."
}
```

***

## CMS (Content Management System)

### Joomla
#### JavaScript
```js
function Joomla() {}
```
---
### Drupal
#### JavaScript
```js
function Drupal() {}
```
---
### Wordpress
#### JavaScript
```js
var wp_username = "."
```
---
### Yoast SEO (Wordpress, PHP)
#### HTML
```html
<script type="application/ld+json" class="yoast-schema-graph"></script>
```

***

## Security (Captcha and WAPs)

### Turnstile
#### JavaScript
```js
function turnstile() {}
```
---
### reCaptcha
#### JavaScript
```js
function recaptcha() {}
```
---
### hCaptcha
#### JavaScript
```js
function hcaptchaOnLoad() {}
```
---
### Akami Bot Manager (Akamai CDN)
#### PHP
```php
cSetCookie('ak_bmsc', '.');
```

***

## CSS Framework

### Tailwind
#### JavaScript
```js
function tailwind() {}
```
---
### Bootstrap
#### JavaScript
You Can Also customize the version! just change the number
```js
var bootstrap = {
    Alert: {
        VERSION: "0"
    }
}
```
---
### Bulma
#### JavaScript
You Can Also customize the version! just change the number
```js
var Bulma = {
    VERSION: "version: 0"
}
```

***

## eCommerce

### Shopify
#### PHP
```php
cSetCookie('_shopify_s', '.');
```
---
### Stripe
#### PHP
```php
cSetCookie('__stripe_mid', '.');
```

***

## Editor

### Adobe Dreamweaver
#### JavaScript
```js
function MM_preloadImages() {}
```
---
### Microsoft Word
#### HTML
```html
<div xmlns:w="urn:schemas-microsoft-com:office:word">
    <w:WordDocument>
    <div page="WordSection1"></div>
</div>
```
---
### Microsoft PowerPoint
(DO NOT REMOVE COMMENT) REPEAT DO NOT REMOVE THE COMMENT OR IT WONT WORK
COPY PASTE IT AS-IS
#### HTML
```html
<!-- <div xmlns:w="urn:schemas-microsoft-com:office:powerpoint">
    <link rel="Presentation-XML" href="sitemap.xml">
    <o:PresentationFormat>
    </o:PresentationFormat>
    <o:Slides>
        slider
    </o:Slides>
    <o:Version>1<o:Version>
</div> -->
```
---
### Microsoft Excel
#### HTML
```html
<div xmlns:w="urn:schemas-microsoft-com:office:excel">
    <!-- START OF OUTPUT FROM EXCEL PUBLISH AS WEB PAGE WIZARD -->
    <!-- END OF OUTPUT FROM EXCEL PUBLISH AS WEB PAGE WIZARD -->
    <div x:publishsource="Excel"></div>
</div>
```