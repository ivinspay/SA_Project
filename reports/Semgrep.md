# Zulip Semgrep scan report

Commit: f59fabadc7e916d5095e98b83f13a37a7aaf2adc  
Rules: p/default  
Engine: Semgrep Community Edition 1.188.0

**Total alerts: 302**

Critical: 0 · High: 73 · Medium: 225 · Low: 4

## Finding 1 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `analytics/lib/counts.py:269-275`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 2 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `analytics/lib/counts.py:430`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 3 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `corporate/views/installation_activity.py:251-265`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 4 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `corporate/views/remote_billing_page.py:77-122`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 5 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `corporate/views/webhook.py:15-96`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 6 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `docs/production/deployment.md:120`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 7 — Medium

**Rule:** `generic.unicode.security.bidi.contains-bidirectional-characters`  
**Location:** `locale/fa/translations.json:489`  
**CWE:** CWE-94  
Scanner severity label: WARNING  

~~~text
This code contains bidirectional (bidi) characters. While this is useful for support of right-to-left languages such as Arabic or Hebrew, it can also be used to trick language parsers into executing code in a manner that is different from how it is displayed in code editing and review tools. If this is not what you were expecting, please review this code in an editor that can reveal hidden Unicode characters.
~~~

## Finding 8 — Medium

**Rule:** `package_managers.pnpm.pnpm-block-exotic-sub-dependencies.pnpm-block-exotic-sub-dependencies`  
**Location:** `pnpm-workspace.yaml:1`  
**CWE:** CWE-829  
Scanner severity label: MEDIUM  

~~~text
Missing or incorrect blockExoticSubdeps. Set `blockExoticSubdeps: true` to transitive dependencies from being installed from untrusted sources. Added in: v10.26.0 Reference: https://pnpm.io/settings#blockexoticsubdeps
~~~

## Finding 9 — Medium

**Rule:** `package_managers.pnpm.pnpm-trust-policy.pnpm-trust-policy`  
**Location:** `pnpm-workspace.yaml:1`  
**CWE:** CWE-829  
Scanner severity label: MEDIUM  

~~~text
Missing or incorrect trustPolicy. Set `trustPolicy: no-downgrade` to prevent malicious package updates from downgrading security settings. Added in: v10.21.0 Reference: https://pnpm.io/settings#trustpolicy
~~~

## Finding 10 — Medium

**Rule:** `package_managers.pnpm.pnpm-missing-minimum-release-age.pnpm-minimum-release-age`  
**Location:** `pnpm-workspace.yaml:4`  
**CWE:** CWE-829  
Scanner severity label: MEDIUM  

~~~text
This pnpm workspace configuration does not set a minimum release age. Newly published packages can be malicious or unstable. Add `minimumReleaseAge: 10080` (minutes) to wait at least seven days before installing newly published package versions. Added in: v10.16.0 Reference: https://pnpm.io/settings#minimumreleaseage
~~~

## Finding 11 — Medium

**Rule:** `python.lang.security.audit.httpsconnection-detected.httpsconnection-detected`  
**Location:** `puppet/kandra/files/statuspage-pusher:30`  
**CWE:** CWE-295  
Scanner severity label: WARNING  

~~~text
The HTTPSConnection API has changed frequently with minor releases of Python. Ensure you are using the API for your version of Python securely. For example, Python 3 versions prior to 3.4.3 will not verify SSL certificates by default. See https://docs.python.org/3/library/http.client.html#http.client.HTTPSConnection for more information.
~~~

## Finding 12 — Medium

**Rule:** `python.lang.security.audit.dynamic-urllib-use-detected.dynamic-urllib-use-detected`  
**Location:** `puppet/kandra/files/weblate_exporter:32`  
**CWE:** CWE-939  
Scanner severity label: WARNING  

~~~text
Detected a dynamic value being used with urllib. urllib supports 'file://' schemes, so a dynamic value controlled by a malicious actor may allow them to read arbitrary files. Audit uses of urllib calls to ensure user data cannot control the URLs, or consider using the 'requests' library instead.
~~~

## Finding 13 — High

**Rule:** `generic.nginx.security.header-injection.header-injection`  
**Location:** `puppet/zulip/files/nginx/zulip-include-frontend/uploads-internal.conf:2-69`  
**CWE:** CWE-113  
Scanner severity label: ERROR  

~~~text
The $s3_hostname path parameter is added as a header in the response. This could allow an attacker to inject a newline and add a new header into the response. This is called HTTP response splitting. To fix, do not allow whitespace in the path parameter: '[^\s]+'.
~~~

## Finding 14 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `puppet/zulip/files/postgresql/process_fts_updates:90-100`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 15 — Medium

**Rule:** `ruby.lang.security.dangerous-exec.dangerous-exec`  
**Location:** `puppet/zulip/lib/puppet/functions/get_django_setting_slow.rb:20`  
**CWE:** CWE-94  
Scanner severity label: WARNING  

~~~text
Detected non-static command inside Open3.capture3. Audit the input to 'Open3.capture3'. If unverified user data can reach this call site, this is a code injection vulnerability. A malicious actor can inject a malicious script to execute arbitrary code.
~~~

## Finding 16 — Medium

**Rule:** `package_managers.uv.uv-missing-dependency-cooldown.uv-missing-dependency-cooldown`  
**Location:** `pyproject.toml:350`  
**CWE:** CWE-829  
Scanner severity label: MEDIUM  

~~~text
This pyproject.toml configures uv but does not set a dependency cooldown. Newly published packages can be malicious or unstable. Add `exclude-newer = "7 days"` under `[tool.uv]` to wait 7 days before resolving newly published package versions. Added in: 0.9.17 Reference: https://docs.astral.sh/uv/concepts/resolution/#dependency-cooldowns
~~~

## Finding 17 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `scripts/lib/puppet_cache.py:31`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 18 — Medium

**Rule:** `python.lang.security.audit.dynamic-urllib-use-detected.dynamic-urllib-use-detected`  
**Location:** `scripts/lib/puppet_cache.py:68-70`  
**CWE:** CWE-939  
Scanner severity label: WARNING  

~~~text
Detected a dynamic value being used with urllib. urllib supports 'file://' schemes, so a dynamic value controlled by a malicious actor may allow them to read arbitrary files. Audit uses of urllib calls to ensure user data cannot control the URLs, or consider using the 'requests' library instead.
~~~

## Finding 19 — Medium

**Rule:** `python.lang.security.audit.dynamic-urllib-use-detected.dynamic-urllib-use-detected`  
**Location:** `scripts/lib/puppet_cache.py:84-86`  
**CWE:** CWE-939  
Scanner severity label: WARNING  

~~~text
Detected a dynamic value being used with urllib. urllib supports 'file://' schemes, so a dynamic value controlled by a malicious actor may allow them to read arbitrary files. Audit uses of urllib calls to ensure user data cannot control the URLs, or consider using the 'requests' library instead.
~~~

## Finding 20 — Medium

**Rule:** `python.lang.security.audit.exec-detected.exec-detected`  
**Location:** `scripts/lib/setup_path.py:23`  
**CWE:** CWE-95  
Scanner severity label: WARNING  

~~~text
Detected the use of exec(). exec() can be dangerous if used to evaluate dynamic content. If this content can be input from outside the program, this may be a code injection vulnerability. Ensure evaluated content is not definable by external sources.
~~~

## Finding 21 — High

**Rule:** `python.lang.security.use-defused-xmlrpc.use-defused-xmlrpc`  
**Location:** `scripts/lib/supervisor.py:4`  
**CWE:** CWE-776  
Scanner severity label: ERROR  

~~~text
Detected use of xmlrpc. xmlrpc is not inherently safe from vulnerabilities. Use defusedxml.xmlrpc instead.
~~~

## Finding 22 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `scripts/lib/zulip_tools.py:386`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 23 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `scripts/lib/zulip_tools.py:459`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 24 — Low

**Rule:** `python.lang.security.audit.insecure-transport.requests.request-session-with-http.request-session-with-http`  
**Location:** `scripts/reload-clients:51`  
**CWE:** CWE-319  
Scanner severity label: INFO  

~~~text
Detected a request using 'http://'. This request will be unencrypted. Use 'https://' instead.
~~~

## Finding 25 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/confirmation/confirm_preregistrationuser.html:16-24`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 26 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/confirmation/redirect_to_post.html:23-26`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 27 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/billing/remote_billing_server_deactivate.html:25-45`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 28 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/current_plan_forms_support.html:1-10`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 29 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/current_plan_forms_support.html:13-20`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 30 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/current_plan_forms_support.html:23-37`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 31 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/next_plan_details.html:21-26`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 32 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/next_plan_forms_support.html:2-14`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 33 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/next_plan_forms_support.html:16-23`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 34 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/realm_details.html:101-107`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 35 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/realm_details.html:109-124`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 36 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/realm_details.html:125-139`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 37 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/realm_details.html:140-156`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 38 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/realm_details.html:157-165`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 39 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/realm_details.html:166-176`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 40 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/realm_details.html:244-249`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 41 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/remote_server_support.html:158-163`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 42 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/remote_server_support.html:168-184`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 43 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/sponsorship_discount_forms.html:1-16`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 44 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/sponsorship_discount_forms.html:54-60`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 45 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/sponsorship_forms_support.html:2-11`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 46 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/sponsorship_forms_support.html:14-21`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 47 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/corporate/support/support.html:54-59`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 48 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/accounts_send_confirm.html:28-35`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 49 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/accounts_send_confirm.html:37-40`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 50 — Medium

**Rule:** `html.security.audit.missing-integrity.missing-integrity`  
**Location:** `templates/zerver/app/index.html:27`  
**CWE:** CWE-353  
Scanner severity label: WARNING  

~~~text
This tag is missing an 'integrity' subresource integrity attribute. The 'integrity' attribute allows for the browser to verify that externally hosted files (for example from a CDN) are delivered without unexpected manipulation. Without this attribute, if an attacker can modify the externally hosted resource, this could lead to XSS and other types of attacks. To prevent this, include the base64-encoded cryptographic hash of the resource (file) you’re telling the browser to fetch in the 'integrity' attribute for all externally hosted files.
~~~

## Finding 51 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/app/index.html:283-284`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 52 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/create_realm/create_demo_realm.html:18-30`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 53 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/create_user/accounts_home.html:57-73`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 54 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/development/dev_login.html:99-108`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 55 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/development/dev_login.html:111-113`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 56 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/development/dev_login.html:114-116`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 57 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/development/dev_login.html:117-119`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 58 — Medium

**Rule:** `python.django.security.audit.xss.template-autoescape-off.template-autoescape-off`  
**Location:** `templates/zerver/email.html:20`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected a template block where autoescaping is explicitly disabled with '{% autoescape off %}'. This allows rendering of raw HTML in this segment. Turn autoescaping on to prevent cross-site scripting (XSS). If you must do this, consider instead, using `mark_safe` in Python code.
~~~

## Finding 59 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/find_account.html:48-59`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 60 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `templates/zerver/integrations/hubot.md:23`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 61 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `templates/zerver/integrations/include/change-zulip-config-file.md:7`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 62 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/login.html:149-156`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 63 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/marketing_nav.html:182-183`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 64 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/marketing_nav.html:348-349`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 65 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/portico-header-dropdown.html:15-16`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 66 — Medium

**Rule:** `python.django.security.django-no-csrf-token.django-no-csrf-token`  
**Location:** `templates/zerver/slack_import.html:146-150`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Manually-created forms in django templates should specify a csrf_token to prevent CSRF attacks.
~~~

## Finding 67 — Low

**Rule:** `javascript.lang.security.audit.unsafe-formatstring.unsafe-formatstring`  
**Location:** `tools/check-openapi.ts:70`  
**CWE:** CWE-134  
Scanner severity label: INFO  

~~~text
Detected string concatenation with a non-literal variable in a util.format / console.log function. If an attacker injects a format specifier in the string, it will forge the log message. Try to use constant values for the format string.
~~~

## Finding 68 — Medium

**Rule:** `python.lang.security.audit.dynamic-urllib-use-detected.dynamic-urllib-use-detected`  
**Location:** `tools/droplets/create.py:48`  
**CWE:** CWE-939  
Scanner severity label: WARNING  

~~~text
Detected a dynamic value being used with urllib. urllib supports 'file://' schemes, so a dynamic value controlled by a malicious actor may allow them to read arbitrary files. Audit uses of urllib calls to ensure user data cannot control the URLs, or consider using the 'requests' library instead.
~~~

## Finding 69 — Medium

**Rule:** `python.lang.security.audit.dynamic-urllib-use-detected.dynamic-urllib-use-detected`  
**Location:** `tools/droplets/create.py:62`  
**CWE:** CWE-939  
Scanner severity label: WARNING  

~~~text
Detected a dynamic value being used with urllib. urllib supports 'file://' schemes, so a dynamic value controlled by a malicious actor may allow them to read arbitrary files. Audit uses of urllib calls to ensure user data cannot control the URLs, or consider using the 'requests' library instead.
~~~

## Finding 70 — Medium

**Rule:** `python.lang.security.audit.dynamic-urllib-use-detected.dynamic-urllib-use-detected`  
**Location:** `tools/droplets/create.py:81`  
**CWE:** CWE-939  
Scanner severity label: WARNING  

~~~text
Detected a dynamic value being used with urllib. urllib supports 'file://' schemes, so a dynamic value controlled by a malicious actor may allow them to read arbitrary files. Audit uses of urllib calls to ensure user data cannot control the URLs, or consider using the 'requests' library instead.
~~~

## Finding 71 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `tools/lib/provision.py:371`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 72 — Low

**Rule:** `python.lang.security.audit.insecure-transport.requests.request-with-http.request-with-http`  
**Location:** `tools/lib/test_server.py:49`  
**CWE:** CWE-319  
Scanner severity label: INFO  

~~~text
Detected a request using 'http://'. This request will be unencrypted, and attackers could listen into traffic on the network and be able to obtain sensitive information. Use 'https://' instead.
~~~

## Finding 73 — Medium

**Rule:** `python.lang.security.audit.dynamic-urllib-use-detected.dynamic-urllib-use-detected`  
**Location:** `tools/notify-if-api-docs-changed:39`  
**CWE:** CWE-939  
Scanner severity label: WARNING  

~~~text
Detected a dynamic value being used with urllib. urllib supports 'file://' schemes, so a dynamic value controlled by a malicious actor may allow them to read arbitrary files. Audit uses of urllib calls to ensure user data cannot control the URLs, or consider using the 'requests' library instead.
~~~

## Finding 74 — High

**Rule:** `dockerfile.security.missing-user.missing-user`  
**Location:** `tools/setup/dev-vagrant-docker/Dockerfile:53`  
**CWE:** CWE-250  
Scanner severity label: ERROR  

~~~text
By not specifying a USER, a program in the container may run as 'root'. This is a security hazard. If an attacker can control a process running as root, they may have control over the container. Ensure that the last USER in a Dockerfile is a USER other than 'root'.
~~~

## Finding 75 — Low

**Rule:** `python.lang.security.audit.insecure-transport.requests.request-with-http.request-with-http`  
**Location:** `tools/test-js-with-puppeteer:81`  
**CWE:** CWE-319  
Scanner severity label: INFO  

~~~text
Detected a request using 'http://'. This request will be unencrypted, and attackers could listen into traffic on the network and be able to obtain sensitive information. Use 'https://' instead.
~~~

## Finding 76 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/icons/template.hbs:5`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 77 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/src/compose_paste.ts:681`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `options` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 78 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/src/localstorage.ts:79`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `regex` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 79 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/src/localstorage.ts:79`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `version` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 80 — Medium

**Rule:** `javascript.browser.security.raw-html-concat.raw-html-concat`  
**Location:** `web/src/portico/signup.ts:156`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
User controlled data in a HTML string may result in XSS
~~~

## Finding 81 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/src/typeahead.ts:290-292`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `query` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 82 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/src/typeahead.ts:293-295`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `query` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 83 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/src/util.ts:312`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `search_term` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 84 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/src/util.ts:312`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `word_separator_regex` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 85 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/channel_message_link.hbs:8`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 86 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/channel_message_link.hbs:18`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 87 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/dialog_widget.hbs:8`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 88 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/dialog_widget.hbs:21`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 89 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/dialog_widget.hbs:33`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 90 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/empty_feed_notice.hbs:2`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 91 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/empty_feed_notice.hbs:18`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 92 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/favicon.svg.hbs:7`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 93 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/inbox_view/inbox_row.hbs:18`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 94 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/markdown_help.hbs:17`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 95 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/markdown_help.hbs:19`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 96 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/markdown_help.hbs:20`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 97 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/markdown_help.hbs:20`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 98 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/navbar_icon_and_title.hbs:10`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 99 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/print_info_overlay.hbs:4`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 100 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/recent_view_row.hbs:30`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 101 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/recent_view_row.hbs:57`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 102 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/recipient_row.hbs:36`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 103 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/recipient_row.hbs:97`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 104 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/recipient_row.hbs:123`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 105 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/search_list_item.hbs:4`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 106 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/search_list_item.hbs:11`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 107 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/settings/admin_linkifier_list.hbs:9`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 108 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/single_message.hbs:25`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 109 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/topic_link.hbs:8`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 110 — Medium

**Rule:** `javascript.express.security.audit.xss.mustache.explicit-unescape.template-explicit-unescape`  
**Location:** `web/templates/topic_link.hbs:18`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected an explicit unescape in a Mustache template, using triple braces '{{{...}}}' or ampersand '&'. If external data can reach these locations, your application is exposed to a cross-site scripting (XSS) vulnerability. If you must do this, ensure no external data can reach this location.
~~~

## Finding 111 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/third/marked/lib/marked.cjs:321`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `src` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 112 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/third/marked/lib/marked.cjs:1478`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `opt` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 113 — Medium

**Rule:** `javascript.lang.security.audit.detect-non-literal-regexp.detect-non-literal-regexp`  
**Location:** `web/third/marked/lib/marked.cjs:1478`  
**CWE:** CWE-1333  
Scanner severity label: WARNING  

~~~text
RegExp() called with a `regex` function argument, this might allow an attacker to cause a Regular Expression Denial-of-Service (ReDoS) within your application as RegExP blocks the main thread. For this reason, it is recommended to use hardcoded regexes instead. If your regex is run on user-controlled input, consider performing input validation or use a regex checking/sanitization library such as https://www.npmjs.com/package/recheck to verify that the regex does not appear vulnerable to ReDoS.
~~~

## Finding 114 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/actions/message_flags.py:35-40`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 115 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/actions/message_flags.py:53-55`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 116 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/actions/message_flags.py:101-110`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 117 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/actions/message_flags.py:151-161`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 118 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/actions/message_flags.py:237-243`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 119 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/actions/message_flags.py:250-255`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 120 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/actions/presence.py:263`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 121 — Medium

**Rule:** `python.django.security.audit.unvalidated-password.unvalidated-password`  
**Location:** `zerver/actions/user_settings.py:223`  
**CWE:** CWE-521  
Scanner severity label: WARNING  

~~~text
The password on 'user_profile' is being set without validating the password. Call django.contrib.auth.password_validation.validate_password() with validation functions before setting the password. See https://docs.djangoproject.com/en/3.0/topics/auth/passwords/ for more information.
~~~

## Finding 122 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/data_import/slack.py:1960`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Slack token validation request failed: %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 123 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/data_import/slack.py:1971`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Slack token is invalid: %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 124 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/decorator.py:382-417`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 125 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/decorator.py:738-747`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 126 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/decorator.py:802-845`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 127 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/decorator.py:984-1001`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 128 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/forms.py:438-440`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Password reset attempted for %s even though password auth is disabled." being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 129 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/forms.py:457-461`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Too many password reset attempts for email %s from %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 130 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/forms.py:552-556`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "User attempted password login to wrong subdomain %s. Matching accounts: %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 131 — Medium

**Rule:** `python.lang.security.audit.non-literal-import.non-literal-import`  
**Location:** `zerver/lib/bot_config.py:70`  
**CWE:** CWE-706  
Scanner severity label: WARNING  

~~~text
Untrusted user input in `importlib.import_module()` function allows an attacker to load arbitrary code. Avoid dynamic values in `importlib.import_module()` or use a whitelist to prevent running untrusted code.
~~~

## Finding 132 — Medium

**Rule:** `python.lang.security.audit.non-literal-import.non-literal-import`  
**Location:** `zerver/lib/bot_lib.py:38`  
**CWE:** CWE-706  
Scanner severity label: WARNING  

~~~text
Untrusted user input in `importlib.import_module()` function allows an attacker to load arbitrary code. Avoid dynamic values in `importlib.import_module()` or use a whitelist to prevent running untrusted code.
~~~

## Finding 133 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:179`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 134 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/cache.py:497`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 135 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1103`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 136 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1107`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 137 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1111`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 138 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1131`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 139 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1139`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 140 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1143`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 141 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1161`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 142 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/cache.py:1424`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 143 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/cache_invalidation_buffer.py:168`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 144 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/cache_invalidation_buffer.py:186`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 145 — Medium

**Rule:** `python.django.security.audit.unvalidated-password.unvalidated-password`  
**Location:** `zerver/lib/create_user.py:146`  
**CWE:** CWE-521  
Scanner severity label: WARNING  

~~~text
The password on 'user_profile' is being set without validating the password. Call django.contrib.auth.password_validation.validate_password() with validation functions before setting the password. See https://docs.djangoproject.com/en/3.0/topics/auth/passwords/ for more information.
~~~

## Finding 146 — Medium

**Rule:** `python.flask.security.xss.audit.explicit-unescape-with-markup.explicit-unescape-with-markup`  
**Location:** `zerver/lib/email_notifications.py:309`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected explicitly unescaped content using 'Markup()'. This permits the unescaped data to include unescaped HTML which could result in cross-site scripting. Ensure this data is not externally controlled, or consider rewriting to not use 'Markup()'.
~~~

## Finding 147 — Medium

**Rule:** `python.flask.security.xss.audit.explicit-unescape-with-markup.explicit-unescape-with-markup`  
**Location:** `zerver/lib/email_notifications.py:331`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected explicitly unescaped content using 'Markup()'. This permits the unescaped data to include unescaped HTML which could result in cross-site scripting. Ensure this data is not externally controlled, or consider rewriting to not use 'Markup()'.
~~~

## Finding 148 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/export.py:3119`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 149 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/lib/integrations.py:376-381`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 150 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/lib/logging_util.py:88`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 151 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/message.py:884-889`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 152 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/message.py:932-934`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 153 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/message.py:1468-1469`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 154 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/migrate.py:36`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 155 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/migrate.py:46`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 156 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/migrate.py:53`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 157 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/migrate.py:135`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 158 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/migrate.py:137-141`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 159 — Medium

**Rule:** `python.django.security.audit.raw-query.avoid-raw-sql`  
**Location:** `zerver/lib/narrow.py:237`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected the use of 'RawSQL' or 'raw' indicating the execution of a non-parameterized SQL query. This could lead to a SQL injection and therefore protected information could be leaked. Instead, use Django ORM and parameterized queries before raw SQL. An example of using the Django ORM is: `People.objects.get(name='Bob')`
~~~

## Finding 160 — Medium

**Rule:** `python.django.security.audit.raw-query.avoid-raw-sql`  
**Location:** `zerver/lib/narrow.py:690-698`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected the use of 'RawSQL' or 'raw' indicating the execution of a non-parameterized SQL query. This could lead to a SQL injection and therefore protected information could be leaked. Instead, use Django ORM and parameterized queries before raw SQL. An example of using the Django ORM is: `People.objects.get(name='Bob')`
~~~

## Finding 161 — Medium

**Rule:** `python.django.security.audit.raw-query.avoid-raw-sql`  
**Location:** `zerver/lib/narrow.py:699-707`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected the use of 'RawSQL' or 'raw' indicating the execution of a non-parameterized SQL query. This could lead to a SQL injection and therefore protected information could be leaked. Instead, use Django ORM and parameterized queries before raw SQL. An example of using the Django ORM is: `People.objects.get(name='Bob')`
~~~

## Finding 162 — Medium

**Rule:** `python.django.security.audit.raw-query.avoid-raw-sql`  
**Location:** `zerver/lib/narrow.py:709-714`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected the use of 'RawSQL' or 'raw' indicating the execution of a non-parameterized SQL query. This could lead to a SQL injection and therefore protected information could be leaked. Instead, use Django ORM and parameterized queries before raw SQL. An example of using the Django ORM is: `People.objects.get(name='Bob')`
~~~

## Finding 163 — Medium

**Rule:** `python.django.security.audit.raw-query.avoid-raw-sql`  
**Location:** `zerver/lib/narrow.py:747-752`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected the use of 'RawSQL' or 'raw' indicating the execution of a non-parameterized SQL query. This could lead to a SQL injection and therefore protected information could be leaked. Instead, use Django ORM and parameterized queries before raw SQL. An example of using the Django ORM is: `People.objects.get(name='Bob')`
~~~

## Finding 164 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/lib/push_notifications.py:301-303`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "APNs: Removing invalid/expired token %s (%s)" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 165 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/lib/push_notifications.py:646-650`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Deleting push tokens based on response from bouncer: Android: %s, Apple: %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 166 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/push_notifications.py:1177-1178`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 167 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/lib/push_notifications.py:1617-1620`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Clearing `push_token_id` for Device rows with the following token IDs based on response from bouncer: %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 168 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/lib/push_registration.py:119-123`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Bouncer error cleaning up legacy push token for user %s: %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 169 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/query_helpers.py:26-29`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 170 — Medium

**Rule:** `python.django.security.audit.xss.direct-use-of-httpresponse.direct-use-of-httpresponse`  
**Location:** `zerver/lib/response.py:90`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected data rendered directly to the end user via 'HttpResponse' or a similar object. This bypasses Django's built-in cross-site scripting (XSS) defenses and could result in an XSS vulnerability. Use Django's template engine to safely render HTML.
~~~

## Finding 171 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/lib/rest.py:117-217`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 172 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/retention.py:125-129`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 173 — Medium

**Rule:** `python.lang.security.audit.non-literal-import.non-literal-import`  
**Location:** `zerver/lib/sessions.py:26`  
**CWE:** CWE-706  
Scanner severity label: WARNING  

~~~text
Untrusted user input in `importlib.import_module()` function allows an attacker to load arbitrary code. Avoid dynamic values in `importlib.import_module()` or use a whitelist to prevent running untrusted code.
~~~

## Finding 174 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/singleton_bmemcached.py:72`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 175 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/singleton_bmemcached.py:83`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 176 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/lib/streams.py:422`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 177 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/lib/streams.py:432`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 178 — Medium

**Rule:** `python.django.security.audit.xss.filter-with-is-safe.filter-with-is-safe`  
**Location:** `zerver/lib/templates.py:55-81`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected Django filters flagged with 'is_safe'. 'is_safe' tells Django not to apply escaping on the value returned by this filter (although the input is escaped). Used improperly, 'is_safe' could expose your application to cross-site scripting (XSS) vulnerabilities. Ensure this filter does not 1) add HTML characters, 2) remove characters, or 3) use external data in any way. Consider instead removing 'is_safe' and explicitly marking safe content with 'mark_safe()'.
~~~

## Finding 179 — Medium

**Rule:** `python.django.security.audit.xss.filter-with-is-safe.filter-with-is-safe`  
**Location:** `zerver/lib/templates.py:97-196`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected Django filters flagged with 'is_safe'. 'is_safe' tells Django not to apply escaping on the value returned by this filter (although the input is escaped). Used improperly, 'is_safe' could expose your application to cross-site scripting (XSS) vulnerabilities. Ensure this filter does not 1) add HTML characters, 2) remove characters, or 3) use external data in any way. Consider instead removing 'is_safe' and explicitly marking safe content with 'mark_safe()'.
~~~

## Finding 180 — Medium

**Rule:** `python.django.security.audit.avoid-mark-safe.avoid-mark-safe`  
**Location:** `zerver/lib/templates.py:194`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
'mark_safe()' is used to mark a string as "safe" for HTML output. This disables escaping and could therefore subject the content to XSS attacks. Use 'django.utils.html.format_html()' to build HTML for rendering instead.
~~~

## Finding 181 — Medium

**Rule:** `python.django.security.audit.avoid-mark-safe.avoid-mark-safe`  
**Location:** `zerver/lib/templates.py:196`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
'mark_safe()' is used to mark a string as "safe" for HTML output. This disables escaping and could therefore subject the content to XSS attacks. Use 'django.utils.html.format_html()' to build HTML for rendering instead.
~~~

## Finding 182 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/test_cache_backends.py:63`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 183 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/test_cache_backends.py:74`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 184 — Medium

**Rule:** `python.lang.security.deserialization.pickle.avoid-pickle`  
**Location:** `zerver/lib/test_cache_backends.py:105`  
**CWE:** CWE-502  
Scanner severity label: WARNING  

~~~text
Avoid using `pickle`, which is known to lead to code execution vulnerabilities. When unpickling, the serialized data could be manipulated to run arbitrary code. Instead, consider serializing the relevant data as JSON or a similar text-based serialization format.
~~~

## Finding 185 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/test_classes.py:1360-1361`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 186 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/test_classes.py:1368-1369`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 187 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/user_groups.py:1080`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 188 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/user_groups.py:1107`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 189 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/user_message.py:108`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 190 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/lib/user_topics.py:206`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 191 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/lib/users.py:270-272`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 192 — Medium

**Rule:** `python.lang.security.audit.non-literal-import.non-literal-import`  
**Location:** `zerver/lib/webhooks/common.py:276`  
**CWE:** CWE-706  
Scanner severity label: WARNING  

~~~text
Untrusted user input in `importlib.import_module()` function allows an attacker to load arbitrary code. Avoid dynamic values in `importlib.import_module()` or use a whitelist to prevent running untrusted code.
~~~

## Finding 193 — Medium

**Rule:** `python.django.security.audit.unvalidated-password.unvalidated-password`  
**Location:** `zerver/management/commands/change_password.py:69`  
**CWE:** CWE-521  
Scanner severity label: WARNING  

~~~text
The password on 'u' is being set without validating the password. Call django.contrib.auth.password_validation.validate_password() with validation functions before setting the password. See https://docs.djangoproject.com/en/3.0/topics/auth/passwords/ for more information.
~~~

## Finding 194 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/management/commands/export_search.py:309-311`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 195 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/migrations/0032_verify_all_medium_avatar_images.py:22`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 196 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/migrations/0177_user_message_add_and_index_is_private_flag.py:30-31`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 197 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0423_fix_email_gateway_attachment_owner.py:102-108`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 198 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0423_fix_email_gateway_attachment_owner.py:143-148`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 199 — Medium

**Rule:** `python.lang.security.audit.formatted-sql-query.formatted-sql-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:33-35`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected possible formatted SQL query. Use parameterized queries instead.
~~~

## Finding 200 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:33-35`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 201 — Medium

**Rule:** `python.lang.security.audit.formatted-sql-query.formatted-sql-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:36`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected possible formatted SQL query. Use parameterized queries instead.
~~~

## Finding 202 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:36`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 203 — Medium

**Rule:** `python.lang.security.audit.formatted-sql-query.formatted-sql-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:49-51`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected possible formatted SQL query. Use parameterized queries instead.
~~~

## Finding 204 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:49-51`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 205 — Medium

**Rule:** `python.lang.security.audit.formatted-sql-query.formatted-sql-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:52`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
Detected possible formatted SQL query. Use parameterized queries instead.
~~~

## Finding 206 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0531_convert_most_ids_to_bigints.py:52`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 207 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/migrations/0544_copy_avatar_images.py:50`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 208 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0564_purge_nagios_messages.py:59`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 209 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0564_purge_nagios_messages.py:66-70`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 210 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0564_purge_nagios_messages.py:74-78`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 211 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0564_purge_nagios_messages.py:79-83`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 212 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0680_rename_general_chat_to_empty_string_topic.py:69`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 213 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0696_rename_no_topic_to_empty_string_topic.py:69`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 214 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0705_stream_subscriber_count_data_migration.py:44`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 215 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0772_clean_up_imageattachments.py:17`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 216 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0772_clean_up_imageattachments.py:43`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 217 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0782_delete_unused_anonymous_groups.py:106-110`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 218 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0782_delete_unused_anonymous_groups.py:111-115`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 219 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0782_delete_unused_anonymous_groups.py:116-120`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 220 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py:31`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 221 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py:135-140`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 222 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py:154-160`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 223 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0791_alter_archivedusermessage_user_profile_and_more.py:22-26`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 224 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0793_alter_directmessagegroup_huddle_hash_and_more.py:21`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 225 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:25-30`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 226 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:32-37`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 227 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:40-45`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 228 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:54-58`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 229 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py:33`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 230 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py:157-162`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 231 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py:176-182`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 232 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0810_delete_unused_anonymous_groups.py:105-109`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 233 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0810_delete_unused_anonymous_groups.py:110-114`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 234 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/migrations/0810_delete_unused_anonymous_groups.py:115-119`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 235 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/models/clients.py:75`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 236 — Medium

**Rule:** `python.lang.security.insecure-hash-algorithms.insecure-hash-algorithm-sha1`  
**Location:** `zerver/models/recipients.py:140`  
**CWE:** CWE-327  
Scanner severity label: WARNING  

~~~text
Detected SHA1 hash algorithm which is considered insecure. SHA1 is not collision resistant and is therefore not suitable as a cryptographic signature. Use SHA256 or SHA3 instead.
~~~

## Finding 237 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/models/streams.py:353-357`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 238 — Medium

**Rule:** `python.django.security.audit.unvalidated-password.unvalidated-password`  
**Location:** `zerver/models/users.py:999`  
**CWE:** CWE-521  
Scanner severity label: WARNING  

~~~text
The password on 'super()' is being set without validating the password. Call django.contrib.auth.password_validation.validate_password() with validation functions before setting the password. See https://docs.djangoproject.com/en/3.0/topics/auth/passwords/ for more information.
~~~

## Finding 239 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/auth.py:645-663`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 240 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/views/auth.py:825`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret log_into_subdomain: Malformed token given: %s being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 241 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/views/auth.py:831`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret log_into_subdomain: Invalid token given: %s being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 242 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/auth.py:1119-1160`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 243 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/auth.py:1163-1190`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 244 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/auth.py:1224-1258`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 245 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/auth.py:1335-1353`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 246 — Medium

**Rule:** `python.django.security.audit.xss.direct-use-of-httpresponse.direct-use-of-httpresponse`  
**Location:** `zerver/views/auth.py:1353`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected data rendered directly to the end user via 'HttpResponse' or a similar object. This bypasses Django's built-in cross-site scripting (XSS) defenses and could result in an XSS vulnerability. Use Django's template engine to safely render HTML.
~~~

## Finding 247 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/development/cache.py:16-23`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 248 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/development/dev_login.py:65-95`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 249 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/development/dev_login.py:105-142`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 250 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/development/dev_login.py:145-164`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 251 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/development/registration.py:36-54`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 252 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/development/registration.py:57-88`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 253 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/development/registration.py:91-104`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 254 — Medium

**Rule:** `python.django.security.audit.xss.direct-use-of-httpresponse.direct-use-of-httpresponse`  
**Location:** `zerver/views/digest.py:31`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected data rendered directly to the end user via 'HttpResponse' or a similar object. This bypasses Django's built-in cross-site scripting (XSS) defenses and could result in an XSS vulnerability. Use Django's template engine to safely render HTML.
~~~

## Finding 255 — Medium

**Rule:** `python.flask.security.xss.audit.explicit-unescape-with-markup.explicit-unescape-with-markup`  
**Location:** `zerver/views/documentation.py:307`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected explicitly unescaped content using 'Markup()'. This permits the unescaped data to include unescaped HTML which could result in cross-site scripting. Ensure this data is not externally controlled, or consider rewriting to not use 'Markup()'.
~~~

## Finding 256 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/llms_txt.py:12-201`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 257 — Medium

**Rule:** `python.django.security.audit.query-set-extra.avoid-query-set-extra`  
**Location:** `zerver/views/read_receipts.py:73-83`  
**CWE:** CWE-89  
Scanner severity label: WARNING  

~~~text
QuerySet.extra' does not provide safeguards against SQL injection and requires very careful use. SQL injection can lead to critical data being stolen by attackers. Instead of using '.extra', use the Django ORM and parameterized queries such as `People.objects.get(name='Bob')`.
~~~

## Finding 258 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/views/registration.py:574-576`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "(%s) Slack token failed validation: %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 259 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/report.py:17-50`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 260 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/sentry.py:29-93`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 261 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/views/streams.py:480`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 262 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/views/streams.py:483`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 263 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/tusd.py:323-366`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 264 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/unsubscribe.py:74-80`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 265 — Medium

**Rule:** `python.django.security.audit.xss.direct-use-of-httpresponse.direct-use-of-httpresponse`  
**Location:** `zerver/views/upload.py:275-277`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected data rendered directly to the end user via 'HttpResponse' or a similar object. This bypasses Django's built-in cross-site scripting (XSS) defenses and could result in an XSS vulnerability. Use Django's template engine to safely render HTML.
~~~

## Finding 266 — Medium

**Rule:** `python.django.security.audit.xss.direct-use-of-httpresponse.direct-use-of-httpresponse`  
**Location:** `zerver/views/upload.py:286`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected data rendered directly to the end user via 'HttpResponse' or a similar object. This bypasses Django's built-in cross-site scripting (XSS) defenses and could result in an XSS vulnerability. Use Django's template engine to safely render HTML.
~~~

## Finding 267 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/views/user_groups.py:107`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 268 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/views/user_groups.py:109`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 269 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/views/user_groups.py:204`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 270 — Medium

**Rule:** `python.lang.security.dangerous-globals-use.dangerous-globals-use`  
**Location:** `zerver/views/user_groups.py:207`  
**CWE:** CWE-96  
Scanner severity label: WARNING  

~~~text
Found non static data as an index to 'globals()'. This is extremely dangerous because it allows an attacker to execute arbitrary code on the system. Refactor your code not to use 'globals()'.
~~~

## Finding 271 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zerver/views/video_calls.py:662-666`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 272 — High

**Rule:** `generic.secrets.security.detected-heroku-api-key.detected-heroku-api-key`  
**Location:** `zerver/webhooks/heroku/fixtures/build_create.json:26`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Heroku API Key detected
~~~

## Finding 273 — High

**Rule:** `generic.secrets.security.detected-aws-access-key-id-value.detected-aws-access-key-id-value`  
**Location:** `zerver/webhooks/heroku/fixtures/build_create.json:26`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file.
~~~

## Finding 274 — High

**Rule:** `generic.secrets.security.detected-heroku-api-key.detected-heroku-api-key`  
**Location:** `zerver/webhooks/heroku/fixtures/build_update.json:37`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Heroku API Key detected
~~~

## Finding 275 — High

**Rule:** `generic.secrets.security.detected-aws-access-key-id-value.detected-aws-access-key-id-value`  
**Location:** `zerver/webhooks/heroku/fixtures/build_update.json:37`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file.
~~~

## Finding 276 — High

**Rule:** `generic.secrets.security.detected-heroku-api-key.detected-heroku-api-key`  
**Location:** `zerver/webhooks/heroku/tests.py:12`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Heroku API Key detected
~~~

## Finding 277 — High

**Rule:** `generic.secrets.security.detected-aws-access-key-id-value.detected-aws-access-key-id-value`  
**Location:** `zerver/webhooks/heroku/tests.py:12`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file.
~~~

## Finding 278 — High

**Rule:** `generic.secrets.security.detected-heroku-api-key.detected-heroku-api-key`  
**Location:** `zerver/webhooks/heroku/tests.py:16`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Heroku API Key detected
~~~

## Finding 279 — High

**Rule:** `generic.secrets.security.detected-aws-access-key-id-value.detected-aws-access-key-id-value`  
**Location:** `zerver/webhooks/heroku/tests.py:16`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file.
~~~

## Finding 280 — High

**Rule:** `generic.secrets.security.detected-heroku-api-key.detected-heroku-api-key`  
**Location:** `zerver/webhooks/heroku/tests.py:46`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Heroku API Key detected
~~~

## Finding 281 — High

**Rule:** `generic.secrets.security.detected-aws-access-key-id-value.detected-aws-access-key-id-value`  
**Location:** `zerver/webhooks/heroku/tests.py:46`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file.
~~~

## Finding 282 — High

**Rule:** `generic.secrets.security.detected-heroku-api-key.detected-heroku-api-key`  
**Location:** `zerver/webhooks/heroku/tests.py:60`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Heroku API Key detected
~~~

## Finding 283 — High

**Rule:** `generic.secrets.security.detected-aws-access-key-id-value.detected-aws-access-key-id-value`  
**Location:** `zerver/webhooks/heroku/tests.py:60`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file.
~~~

## Finding 284 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `zerver/webhooks/jotform/fixtures/response.multipart:8`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 285 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `zerver/webhooks/jotform/fixtures/response_with_colon_comma_characters.multipart:8`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 286 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `zerver/webhooks/jotform/fixtures/screenshot_response.multipart:8`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 287 — High

**Rule:** `generic.secrets.security.detected-aws-access-key-id-value.detected-aws-access-key-id-value`  
**Location:** `zerver/webhooks/openproject/fixtures/attachment_created.json:335`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file.
~~~

## Finding 288 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `zerver/webhooks/travis/fixtures/non_pull_request.json:14`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 289 — High

**Rule:** `generic.secrets.security.detected-generic-api-key.detected-generic-api-key`  
**Location:** `zerver/webhooks/travis/fixtures/pull_request.json:14`  
**CWE:** CWE-798  
Scanner severity label: ERROR  

~~~text
Generic API Key detected
~~~

## Finding 290 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zerver/worker/deferred_work.py:65-68`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Clearing push device tokens for user_profile_id %s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 291 — Medium

**Rule:** `python.lang.security.audit.non-literal-import.non-literal-import`  
**Location:** `zerver/worker/queue_processors.py:23`  
**CWE:** CWE-706  
Scanner severity label: WARNING  

~~~text
Untrusted user input in `importlib.import_module()` function allows an attacker to load arbitrary code. Avoid dynamic values in `importlib.import_module()` or use a whitelist to prevent running untrusted code.
~~~

## Finding 292 — Medium

**Rule:** `python.lang.security.audit.non-literal-import.non-literal-import`  
**Location:** `zerver/worker/queue_processors.py:33`  
**CWE:** CWE-706  
Scanner severity label: WARNING  

~~~text
Untrusted user input in `importlib.import_module()` function allows an attacker to load arbitrary code. Avoid dynamic values in `importlib.import_module()` or use a whitelist to prevent running untrusted code.
~~~

## Finding 293 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zerver/worker/user_activity.py:96`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 294 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zilencer/auth.py:163-170`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 295 — High

**Rule:** `python.sqlalchemy.security.sqlalchemy-execute-raw-query.sqlalchemy-execute-raw-query`  
**Location:** `zilencer/lib/remote_counts.py:75`  
**CWE:** CWE-89  
Scanner severity label: ERROR  

~~~text
Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option.
~~~

## Finding 296 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zilencer/views.py:140-151`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 297 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zilencer/views.py:183-201`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 298 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zilencer/views.py:217-339`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 299 — Medium

**Rule:** `python.django.security.audit.csrf-exempt.no-csrf-exempt`  
**Location:** `zilencer/views.py:354-460`  
**CWE:** CWE-352  
Scanner severity label: WARNING  

~~~text
Detected usage of @csrf_exempt, which indicates that there is no CSRF token set for this route. This could lead to an attacker manipulating the user's account and exfiltration of private data. Instead, create a function without this decorator.
~~~

## Finding 300 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zilencer/views.py:782-788`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret "Deduplicating push registrations for server id:%s user id:%s uuid:%s and tokens:%s" being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 301 — Medium

**Rule:** `python.lang.security.audit.logging.logger-credential-leak.python-logger-credential-disclosure`  
**Location:** `zproject/backends.py:1247`  
**CWE:** CWE-532  
Scanner severity label: WARNING  

~~~text
Detected a python logger call with a potential hardcoded secret Rejecting empty password for %s being logged. This may lead to secret credentials being exposed. Make sure that the logger is not logging  sensitive information.
~~~

## Finding 302 — Medium

**Rule:** `python.flask.security.xss.audit.direct-use-of-jinja2.direct-use-of-jinja2`  
**Location:** `zproject/jinja2/__init__.py:23`  
**CWE:** CWE-79  
Scanner severity label: WARNING  

~~~text
Detected direct use of jinja2. If not done properly, this may bypass HTML escaping which opens up the application to cross-site scripting (XSS) vulnerabilities. Prefer using the Flask method 'render_template()' and templates with a '.html' extension in order to prevent XSS.
~~~

