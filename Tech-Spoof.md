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

### Laravel
```php
cSetCookie('laravel_session', 'PHP NO1');
```

### Codeignator
```php
cSetCookie('ci_session', 'PHP NO1');
```

### ASP.NET
```php
cSetCookie('ASP.NET_SessionId', 'DOTNETSUCKS');
```

### Ruby On Rails
```js
function ReactOnRails() {}
```

### Angular
```js
var ng = {
    coreTokens: "",
    probe: ""
}
```

### Meteor and MongoDB
```js
function Meteor() {}
```

***

## PaaS (Platform as a Service)

### Amazon AWS
```php
header("x-amz-err-code: 0");
```

### Firebase
```php
header("vary: x-fh-requested-host");
```

### Github Pages
```php
header("X-GitHub-Request-Id: 00");
```

***

## DevOps Platform

### Pantheon (PHP, Nginx, MariaDB, Fastly)
```php
header("x-pantheon-styx-hostname: sukmydick.chokunplayz.local");
```

### GitLab
```php
cSetCookie('_gitlab_session', '.');
```

### BitBucket
```js
function bitbucket() {}
```

## Issue Trackers, Monitoring

### Vigil (Rust/Docker)
```html
<p>
    <a href="http://github.com/valeriansaliou/vigil">Vigil</a>
</p>
```

### Jira
```js
var jira = {
   id: "."
}
```

***

## CMS (Content Management System)

### Joomla
```js
function Joomla() {}
```

### Drupal
```js
function Drupal() {}
```

### Wordpress
```js
var wp_username = "."
```

### Yoast SEO (Wordpress, PHP)
```html
<script type="application/ld+json" class="yoast-schema-graph"></script>
```

## Security (Captcha and WAPs)

### Turnstile
```js
function turnstile() {}
```

### reCaptcha
```js
function recaptcha() {}
```

### hCaptcha
```js
function hcaptchaOnLoad() {}
```

### Akami Bot Manager (Akamai CDN)
```php
cSetCookie('ak_bmsc', '.');
```

## CSS Framework

### Tailwind
```js
function tailwind() {}
```

### Bootstrap
```js
var bootstrap = {
    Alert: {
        VERSION: "0"
    }
}
```

### Bulma
```js
var Bulma = {
    VERSION: "version: 0"
}
```

***

## eCommerce

### Shopify
```php
cSetCookie('_shopify_s', '.');
```

### Stripe
```php
cSetCookie('__stripe_mid', '.');
```

***

## Editor

### Adobe Dreamweaver
```js
function MM_preloadImages() {}
```

### Microsoft Word
```html
<div xmlns:w="urn:schemas-microsoft-com:office:word">
    <w:WordDocument>
    <div page="WordSection1"></div>
</div>
```

### Microsoft PowerPoint
(DO NOT REMOVE COMMENT) REPEAT DO NOT REMOVE THE COMMENT OR IT WONT WORK
COPY PASTE IT AS-IS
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

### Microsoft Excel
```html
<div xmlns:w="urn:schemas-microsoft-com:office:excel">
    <!-- START OF OUTPUT FROM EXCEL PUBLISH AS WEB PAGE WIZARD -->
    <!-- END OF OUTPUT FROM EXCEL PUBLISH AS WEB PAGE WIZARD -->
    <div x:publishsource="Excel"></div>
</div>
```