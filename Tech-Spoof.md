# Welcome To Chokun's Tech Stack Spoof
This Will Guide you on how to make a Technology Stack extension think you're running a software you don't actually have
## PHP
Drop this into your PHP code and it should trick the externsion to think you're running a technology
### ChokunPlayZ "cSetCookie" Func
This is REQUIRED for any set cookie function
```php
function cSetCookie($name, $value)
{
    if (!isset($_COOKIE[$name])) {
        setcookie($name, $value, time() + (86400 * 30), "/");
    }
}
```

### Next.js
```php
header("X-Powered-By: Next.js");
```
```js
var __NEXT_DATA__ = ""
```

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

### Pantheon (PHP, Nginx, MariaDB, Fastly)
```php
header("x-pantheon-styx-hostname: sukmydick.chokunplayz.local");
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

### Java
```php
cSetCookie('JSESSIONID', '.');
```

### GitLab
```php
cSetCookie('_gitlab_session', '.');
```

### Shopify
```php
cSetCookie('_shopify_s', '.');
```

### Stripe
```php
cSetCookie('__stripe_mid', '.');
```

### Akami Bot Manager (Akamai CDN)
```php
cSetCookie('ak_bmsc', '.');
```

***

## JS Section

### Adobe Dreamweaver
```js
function MM_preloadImages() {}
```

### Nuxt.js
```js
function $nuxt() {}
```

### Ruby On Rails
```js
function ReactOnRails() {}
```

### Joomla
```js
function Joomla() {}
```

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

### Drupal
```js
function Drupal() {}
```

### Meteor and MongoDB
```js
function Meteor() {}
```

### BitBucket
```js
function bitbucket() {}
```

### Jira
```js
var jira = {
   id: "."
}
```

### Angular
```js
var ng = {
    coreTokens: "",
    probe: ""
}
```

### Wordpress
```js
var wp_username = "."
```

***
## HTML Section
Drop this into any part of your body tag and a technology should show up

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

### Vigil (Rust/Docker)
```html
<p>
    <a href="http://github.com/valeriansaliou/vigil">Vigil</a>
</p>
```

### Yoast SEO (Wordpress, PHP)
```html
<script type="application/ld+json" class="yoast-schema-graph"></script>
```