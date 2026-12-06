# Zulip CodeQL scan report

Commit: f59fabadc7e916d5095e98b83f13a37a7aaf2adc  
Engine: CodeQL 2.27.6  
Languages: Python, JavaScript/TypeScript  
Source: committed files at HEAD

**Total alerts: 70**

Critical: 0 · High: 64 · Medium: 6 · Low: 0

## Finding 1 — High

**Rule:** `py/incomplete-url-substring-sanitization`  
**Location:** `zerver/tests/test_markdown.py:1833`  
Incomplete URL substring sanitization  
Security severity score: 7.8  
Referenced location 1: zerver/tests/test_markdown.py:1833  

~~~text
The string [https://trac.example.com](1) may be at an arbitrary position in the sanitized URL.
~~~

## Finding 2 — Medium

**Rule:** `py/overly-large-range`  
**Location:** `zerver/webhooks/basecamp/view.py:107`  
Overly permissive regular expression range  
Security severity score: 4.0  

~~~text
Suspicious character range that is equivalent to \[A-Z\\[\\\\]^_`a-z\].
~~~

## Finding 3 — High

**Rule:** `py/path-injection`  
**Location:** `zerver/views/upload.py:445`  
Uncontrolled data used in path expression  
Security severity score: 7.5  
Referenced location 1: zerver/views/upload.py:428  
Referenced location : zerver/views/upload.py:428  

~~~text
This path depends on a [user-provided value](1).
~~~

## Finding 4 — High

**Rule:** `py/path-injection`  
**Location:** `zerver/views/upload.py:449`  
Uncontrolled data used in path expression  
Security severity score: 7.5  
Referenced location 1: zerver/views/upload.py:428  
Referenced location : zerver/views/upload.py:428  

~~~text
This path depends on a [user-provided value](1).
~~~

## Finding 5 — Medium

**Rule:** `py/url-redirection`  
**Location:** `tools/run-dev:394`  
URL redirection from remote source  
Security severity score: 6.1  
Referenced location 1: tools/run-dev:393  
Referenced location : tools/run-dev:393  

~~~text
Untrusted URL redirection depends on a [user-provided value](1).
~~~

## Finding 6 — Medium

**Rule:** `py/url-redirection`  
**Location:** `zerver/views/video_calls.py:490`  
URL redirection from remote source  
Security severity score: 6.1  
Referenced location 1: zerver/views/video_calls.py:484  
Referenced location : zerver/views/video_calls.py:484  

~~~text
Untrusted URL redirection depends on a [user-provided value](1).
~~~

## Finding 7 — Medium

**Rule:** `py/url-redirection`  
**Location:** `zerver/views/video_calls.py:504`  
URL redirection from remote source  
Security severity score: 6.1  
Referenced location 1: zerver/views/video_calls.py:498  
Referenced location : zerver/views/video_calls.py:498  

~~~text
Untrusted URL redirection depends on a [user-provided value](1).
~~~

## Finding 8 — Medium

**Rule:** `py/url-redirection`  
**Location:** `zerver/views/video_calls.py:518`  
URL redirection from remote source  
Security severity score: 6.1  
Referenced location 1: zerver/views/video_calls.py:512  
Referenced location : zerver/views/video_calls.py:512  

~~~text
Untrusted URL redirection depends on a [user-provided value](1).
~~~

## Finding 9 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `zerver/lib/avatar_hash.py:15`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: zerver/lib/cache.py:240  
Referenced location 2: zerver/lib/cache.py:240  
Referenced location 3: zerver/lib/cache.py:236  
Referenced location 4: zerver/lib/cache.py:236  
Referenced location 5: zerver/decorator.py:272  
Referenced location 6: zerver/decorator.py:322  
Referenced location 7: zerver/decorator.py:388-394  
Referenced location 8: zerver/decorator.py:61  
Referenced location 9: zerver/models/users.py:1076  
Referenced location 10: zerver/models/users.py:1063  
Referenced location 11: zerver/lib/alert_words.py:18-20  
Referenced location 12: zerver/lib/alert_words.py:21  
Referenced location 13: zproject/backends.py:960  
Referenced location 14: zproject/backends.py:964  
Referenced location 15: zproject/backends.py:1256  
Referenced location 16: zproject/backends.py:1714  
Referenced location : zerver/lib/cache.py:240  
Referenced location : zerver/lib/cache.py:236  

~~~text
[Sensitive data (id)](1) is used in a hashing algorithm (MD5) that is insecure for id hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](2) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (id)](3) is used in a hashing algorithm (MD5) that is insecure for id hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](4) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](5) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](6) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](7) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](8) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](9) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](10) is used in a hashing algorithm (MD5) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (id)](11) is used in a hashing algorithm (MD5) that is insecure.
[Sensitive data (id)](12) is used in a hashing algorithm (MD5) that is insecure.
[Sensitive data (id)](13) is used in a hashing algorithm (MD5) that is insecure.
[Sensitive data (id)](14) is used in a hashing algorithm (MD5) that is insecure.
[Sensitive data (id)](15) is used in a hashing algorithm (MD5) that is insecure.
[Sensitive data (id)](16) is used in a hashing algorithm (MD5) that is insecure.
~~~

## Finding 10 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `zerver/lib/avatar_hash.py:25`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: zerver/lib/cache.py:240  
Referenced location 2: zerver/lib/cache.py:240  
Referenced location 3: zerver/lib/cache.py:236  
Referenced location 4: zerver/lib/cache.py:236  
Referenced location 5: zerver/decorator.py:272  
Referenced location 6: zerver/decorator.py:322  
Referenced location 7: zerver/decorator.py:388-394  
Referenced location 8: zerver/decorator.py:61  
Referenced location 9: zerver/models/users.py:1076  
Referenced location 10: zerver/models/users.py:1063  
Referenced location : zerver/lib/cache.py:240  
Referenced location : zerver/lib/cache.py:236  

~~~text
[Sensitive data (id)](1) is used in a hashing algorithm (SHA256) that is insecure for id hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](2) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (id)](3) is used in a hashing algorithm (SHA256) that is insecure for id hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](4) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](5) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](6) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](7) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](8) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](9) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](10) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
~~~

## Finding 11 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `zerver/lib/cache.py:1131`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: zerver/lib/alert_words.py:18-20  
Referenced location 2: zerver/lib/alert_words.py:21  
Referenced location 3: zproject/backends.py:960  
Referenced location 4: zproject/backends.py:964  
Referenced location 5: zproject/backends.py:1256  
Referenced location 6: zproject/backends.py:1714  
Referenced location : zerver/lib/alert_words.py:18-20  
Referenced location : zerver/lib/alert_words.py:21  
Referenced location : zproject/backends.py:960  
Referenced location : zproject/backends.py:964  

~~~text
[Sensitive data (id)](1) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](2) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](3) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](4) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](5) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](6) is used in a hashing algorithm (SHA1) that is insecure.
~~~

## Finding 12 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `zerver/lib/cache.py:1139`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: zerver/lib/alert_words.py:18-20  
Referenced location 2: zerver/lib/alert_words.py:21  
Referenced location 3: zproject/backends.py:960  
Referenced location 4: zproject/backends.py:964  
Referenced location 5: zproject/backends.py:1256  
Referenced location 6: zproject/backends.py:1714  
Referenced location : zerver/lib/alert_words.py:18-20  
Referenced location : zerver/lib/alert_words.py:21  
Referenced location : zproject/backends.py:960  
Referenced location : zproject/backends.py:964  

~~~text
[Sensitive data (id)](1) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](2) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](3) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](4) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](5) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](6) is used in a hashing algorithm (SHA1) that is insecure.
~~~

## Finding 13 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `zerver/lib/cache.py:1143`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: zerver/lib/alert_words.py:18-20  
Referenced location 2: zerver/lib/alert_words.py:21  
Referenced location 3: zproject/backends.py:960  
Referenced location 4: zproject/backends.py:964  
Referenced location 5: zproject/backends.py:1256  
Referenced location 6: zproject/backends.py:1714  
Referenced location : zerver/lib/alert_words.py:18-20  
Referenced location : zerver/lib/alert_words.py:21  
Referenced location : zproject/backends.py:960  
Referenced location : zproject/backends.py:964  

~~~text
[Sensitive data (id)](1) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](2) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](3) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](4) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](5) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](6) is used in a hashing algorithm (SHA1) that is insecure.
~~~

## Finding 14 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `zerver/lib/initial_password.py:17`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: zerver/lib/initial_password.py:16  
Referenced location : zerver/lib/initial_password.py:16  

~~~text
[Sensitive data (password)](1) is used in a hashing algorithm (SHA256) that is insecure for password hashing, since it is not a computationally expensive hash function.
~~~

## Finding 15 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `zerver/models/recipients.py:140`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: zerver/lib/import_realm.py:521  
Referenced location 2: zerver/lib/recipient_users.py:26  
Referenced location 3: zerver/lib/recipient_users.py:39  
Referenced location 4: zerver/tests/test_import_export.py:174  
Referenced location 5: zerver/tests/test_import_export.py:175  
Referenced location 6: zerver/tests/test_import_export.py:176  
Referenced location 7: zerver/tests/test_import_export.py:173-177  
Referenced location 8: zerver/tests/test_message_fetch.py:2698  
Referenced location 9: zerver/tests/test_message_fetch.py:2721  
Referenced location 10: zerver/tests/test_messages.py:103  
Referenced location 11: zerver/tests/test_messages.py:102-104  
Referenced location 12: zerver/tests/test_messages.py:111  
Referenced location 13: zerver/tests/test_messages.py:110-112  
Referenced location 14: zerver/tests/test_messages.py:18  
Referenced location : zerver/lib/import_realm.py:521  
Referenced location : zerver/lib/recipient_users.py:26  
Referenced location : zerver/lib/recipient_users.py:39  

~~~text
[Sensitive data (id)](1) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](2) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](3) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](3) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](4) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](5) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](6) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](7) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](8) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](9) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](10) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](11) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](12) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](13) is used in a hashing algorithm (SHA1) that is insecure.
[Sensitive data (id)](14) is used in a hashing algorithm (SHA1) that is insecure.
~~~

## Finding 16 — High

**Rule:** `py/weak-sensitive-data-hashing`  
**Location:** `scripts/lib/zulip_tools.py:465`  
Use of a broken or weak cryptographic hashing algorithm on sensitive data  
Security severity score: 7.5  
Referenced location 1: tools/lib/provision_inner.py:335  
Referenced location 2: tools/lib/provision_inner.py:340  
Referenced location : tools/lib/provision_inner.py:335  
Referenced location : tools/lib/provision_inner.py:340  

~~~text
[Sensitive data (password)](1) is used in a hashing algorithm (SHA1) that is insecure for password hashing, since it is not a computationally expensive hash function.
[Sensitive data (password)](2) is used in a hashing algorithm (SHA1) that is insecure for password hashing, since it is not a computationally expensive hash function.
~~~

## Finding 17 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zilencer/auth.py:99`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zilencer/management/commands/populate_billing_realms.py:437  
Referenced location 2: zilencer/views.py:446  
Referenced location : zilencer/management/commands/populate_billing_realms.py:437  
Referenced location : zilencer/views.py:446  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (secret)](2) as clear text.
~~~

## Finding 18 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zproject/backends.py:1588`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/tests/test_auth_backends.py:9794  
Referenced location 6: zerver/actions/user_settings.py:336  
Referenced location 7: zerver/models/users.py:1076  
Referenced location 8: zerver/lib/utils.py:14  
Referenced location 9: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (private)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
This expression logs [sensitive data (password)](9) as clear text.
~~~

## Finding 19 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/management/commands/delete_old_unclaimed_attachments.py:57`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 20 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/export.py:481`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 21 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/export.py:1785`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 22 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/export.py:2377`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 23 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/import_realm.py:1016`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 24 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/import_realm.py:2480`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 25 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `corporate/management/commands/link_customer_to_stripe_id.py:41`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: corporate/management/commands/link_customer_to_stripe_id.py:41  
Referenced location : corporate/management/commands/link_customer_to_stripe_id.py:41  

~~~text
This expression logs [sensitive data (private)](1) as clear text.
~~~

## Finding 26 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zilencer/management/commands/populate_billing_realms.py:270`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zilencer/management/commands/populate_billing_realms.py:437  
Referenced location : zilencer/management/commands/populate_billing_realms.py:437  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
~~~

## Finding 27 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zilencer/management/commands/print_initial_password.py:34`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/print_initial_password.py:34  
Referenced location 5: zilencer/management/commands/print_initial_password.py:34  
Referenced location 6: zilencer/management/commands/sync_api_key.py:24  
Referenced location 7: zerver/actions/user_settings.py:336  
Referenced location 8: zerver/models/users.py:1076  
Referenced location 9: zerver/lib/utils.py:14  
Referenced location 10: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/print_initial_password.py:34  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
This expression logs [sensitive data (password)](9) as clear text.
This expression logs [sensitive data (password)](10) as clear text.
~~~

## Finding 28 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/test_classes.py:1459`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 29 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/tests/test_events.py:584`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zerver/lib/events.py:966  
Referenced location 5: zerver/lib/events.py:970  
Referenced location 6: zerver/lib/events.py:973  
Referenced location 7: zerver/lib/events.py:544  
Referenced location 8: zerver/lib/events.py:524-526  
Referenced location 9: zerver/lib/events.py:543  
Referenced location 10: zerver/lib/events.py:542  
Referenced location 11: zilencer/management/commands/sync_api_key.py:24  
Referenced location 12: zerver/actions/user_settings.py:336  
Referenced location 13: zerver/models/users.py:1076  
Referenced location 14: zerver/lib/utils.py:14  
Referenced location 15: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zerver/lib/events.py:966  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
This expression logs [sensitive data (password)](9) as clear text.
This expression logs [sensitive data (password)](10) as clear text.
This expression logs [sensitive data (password)](11) as clear text.
This expression logs [sensitive data (password)](12) as clear text.
This expression logs [sensitive data (password)](13) as clear text.
This expression logs [sensitive data (password)](14) as clear text.
This expression logs [sensitive data (password)](15) as clear text.
~~~

## Finding 30 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/tests/test_webhooks_common.py:349`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 31 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/worker/thumbnail.py:145`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 32 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/worker/thumbnail.py:176`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 33 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/transfer.py:89`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 34 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/transfer.py:117`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 35 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/transfer.py:147`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 36 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `corporate/views/upgrade.py:66`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: corporate/views/upgrade.py:34  
Referenced location : corporate/views/upgrade.py:34  

~~~text
This expression logs [sensitive data (private)](1) as clear text.
~~~

## Finding 37 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `corporate/views/upgrade.py:116`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: corporate/views/upgrade.py:85  
Referenced location : corporate/views/upgrade.py:85  

~~~text
This expression logs [sensitive data (private)](1) as clear text.
~~~

## Finding 38 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `corporate/views/upgrade.py:166`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: corporate/views/upgrade.py:135  
Referenced location : corporate/views/upgrade.py:135  

~~~text
This expression logs [sensitive data (private)](1) as clear text.
~~~

## Finding 39 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zerver/lib/user_topics.py:172`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zerver/decorator.py:272  
Referenced location 2: zerver/decorator.py:322  
Referenced location 3: zerver/decorator.py:388-394  
Referenced location 4: zilencer/management/commands/sync_api_key.py:24  
Referenced location 5: zerver/actions/user_settings.py:336  
Referenced location 6: zerver/models/users.py:1076  
Referenced location 7: zerver/lib/utils.py:14  
Referenced location 8: zerver/lib/utils.py:17  
Referenced location : zerver/decorator.py:272  
Referenced location : zerver/decorator.py:322  
Referenced location : zerver/decorator.py:388-394  
Referenced location : zilencer/management/commands/sync_api_key.py:24  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (password)](2) as clear text.
This expression logs [sensitive data (password)](3) as clear text.
This expression logs [sensitive data (password)](4) as clear text.
This expression logs [sensitive data (password)](5) as clear text.
This expression logs [sensitive data (password)](6) as clear text.
This expression logs [sensitive data (password)](7) as clear text.
This expression logs [sensitive data (password)](8) as clear text.
~~~

## Finding 40 — High

**Rule:** `py/clear-text-logging-sensitive-data`  
**Location:** `zilencer/views.py:1210`  
Clear-text logging of sensitive information  
Security severity score: 7.5  
Referenced location 1: zilencer/management/commands/populate_billing_realms.py:437  
Referenced location 2: zilencer/views.py:446  
Referenced location : zilencer/management/commands/populate_billing_realms.py:437  
Referenced location : zilencer/views.py:446  

~~~text
This expression logs [sensitive data (password)](1) as clear text.
This expression logs [sensitive data (secret)](2) as clear text.
~~~

## Finding 41 — High

**Rule:** `py/clear-text-storage-sensitive-data`  
**Location:** `scripts/setup/generate_secrets.py:172-173`  
Clear-text storage of sensitive information  
Security severity score: 7.5  
Referenced location 1: scripts/setup/generate_secrets.py:166  
Referenced location : scripts/setup/generate_secrets.py:166  

~~~text
This expression stores [sensitive data (password)](1) as clear text.
~~~

## Finding 42 — High

**Rule:** `py/clear-text-storage-sensitive-data`  
**Location:** `scripts/setup/generate_secrets.py:209`  
Clear-text storage of sensitive information  
Security severity score: 7.5  
Referenced location 1: scripts/setup/generate_secrets.py:120  
Referenced location 2: scripts/setup/generate_secrets.py:166  
Referenced location : scripts/setup/generate_secrets.py:120  
Referenced location : scripts/setup/generate_secrets.py:166  

~~~text
This expression stores [sensitive data (secret)](1) as clear text.
This expression stores [sensitive data (password)](2) as clear text.
~~~

## Finding 43 — High

**Rule:** `js/redos`  
**Location:** `web/src/markdown.ts:780`  
Inefficient regular expression  
Security severity score: 7.5  

~~~text
This part of the regular expression may cause exponential backtracking on strings containing many repetitions of '**'.
~~~

## Finding 44 — High

**Rule:** `js/redos`  
**Location:** `web/third/marked/lib/marked.cjs:476`  
Inefficient regular expression  
Security severity score: 7.5  

~~~text
This part of the regular expression may cause exponential backtracking on strings starting with '*' and containing many repetitions of '**'.
~~~

## Finding 45 — High

**Rule:** `js/xss`  
**Location:** `web/src/compose_paste.ts:141`  
Client-side cross-site scripting  
Security severity score: 7.8  
Referenced location 1: web/src/compose_paste.ts:890  
Referenced location : web/src/compose_paste.ts:890  

~~~text
Cross-site scripting vulnerability due to [user-provided value](1).
~~~

## Finding 46 — High

**Rule:** `js/xss`  
**Location:** `web/src/compose_paste.ts:217`  
Client-side cross-site scripting  
Security severity score: 7.8  
Referenced location 1: web/src/compose_paste.ts:890  
Referenced location : web/src/compose_paste.ts:890  

~~~text
Cross-site scripting vulnerability due to [user-provided value](1).
~~~

## Finding 47 — High

**Rule:** `js/xss`  
**Location:** `web/src/compose_paste.ts:284`  
Client-side cross-site scripting  
Security severity score: 7.8  
Referenced location 1: web/src/compose_paste.ts:890  
Referenced location : web/src/compose_paste.ts:890  

~~~text
Cross-site scripting vulnerability due to [user-provided value](1).
~~~

## Finding 48 — High

**Rule:** `js/xss`  
**Location:** `web/src/compose_paste.ts:597`  
Client-side cross-site scripting  
Security severity score: 7.8  
Referenced location 1: web/src/compose_paste.ts:890  
Referenced location : web/src/compose_paste.ts:890  

~~~text
Cross-site scripting vulnerability due to [user-provided value](1).
~~~

## Finding 49 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/event_status.ts:32`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/event_status.ts:8  
Referenced location : web/src/billing/event_status.ts:8  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 50 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:37-40`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 51 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:62-63`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 52 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:245-246`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 53 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:279-280`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 54 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:295-298`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 55 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:313-316`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 56 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/helpers.ts:171-173`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/event_status.ts:8  
Referenced location : web/src/billing/event_status.ts:8  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 57 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:456-457`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 58 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/billing/billing.ts:481`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/billing/billing.ts:9  
Referenced location : web/src/billing/billing.ts:9  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 59 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/lightbox.ts:271`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/lightbox.ts:555  
Referenced location 2: web/src/lightbox.ts:564  
Referenced location 3: web/src/lightbox.ts:575  
Referenced location 4: web/src/lightbox.ts:587  
Referenced location : web/src/lightbox.ts:555  
Referenced location : web/src/lightbox.ts:564  
Referenced location : web/src/lightbox.ts:575  
Referenced location : web/src/lightbox.ts:587  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
[DOM text](2) is reinterpreted as HTML without escaping meta-characters.
[DOM text](3) is reinterpreted as HTML without escaping meta-characters.
[DOM text](4) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 60 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/lightbox.ts:303`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/lightbox.ts:555  
Referenced location 2: web/src/lightbox.ts:564  
Referenced location 3: web/src/lightbox.ts:575  
Referenced location 4: web/src/lightbox.ts:587  
Referenced location : web/src/lightbox.ts:555  
Referenced location : web/src/lightbox.ts:564  
Referenced location : web/src/lightbox.ts:575  
Referenced location : web/src/lightbox.ts:587  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
[DOM text](2) is reinterpreted as HTML without escaping meta-characters.
[DOM text](3) is reinterpreted as HTML without escaping meta-characters.
[DOM text](4) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 61 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/lightbox.ts:313`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/lightbox.ts:555  
Referenced location 2: web/src/lightbox.ts:564  
Referenced location 3: web/src/lightbox.ts:575  
Referenced location 4: web/src/lightbox.ts:587  
Referenced location : web/src/lightbox.ts:555  
Referenced location : web/src/lightbox.ts:564  
Referenced location : web/src/lightbox.ts:575  
Referenced location : web/src/lightbox.ts:587  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
[DOM text](2) is reinterpreted as HTML without escaping meta-characters.
[DOM text](3) is reinterpreted as HTML without escaping meta-characters.
[DOM text](4) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 62 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/lightbox.ts:328`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/lightbox.ts:555  
Referenced location 2: web/src/lightbox.ts:564  
Referenced location 3: web/src/lightbox.ts:575  
Referenced location 4: web/src/lightbox.ts:587  
Referenced location : web/src/lightbox.ts:555  
Referenced location : web/src/lightbox.ts:564  
Referenced location : web/src/lightbox.ts:575  
Referenced location : web/src/lightbox.ts:587  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
[DOM text](2) is reinterpreted as HTML without escaping meta-characters.
[DOM text](3) is reinterpreted as HTML without escaping meta-characters.
[DOM text](4) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 63 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/portico/signup.ts:250`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/portico/signup.ts:242-244  
Referenced location : web/src/portico/signup.ts:242-244  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 64 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/sidebar_ui.ts:420`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/sidebar_ui.ts:418  
Referenced location : web/src/sidebar_ui.ts:418  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 65 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/sidebar_ui.ts:430`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/sidebar_ui.ts:428  
Referenced location : web/src/sidebar_ui.ts:428  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 66 — High

**Rule:** `js/xss-through-dom`  
**Location:** `web/src/ui_report.ts:25`  
DOM text reinterpreted as HTML  
Security severity score: 7.8  
Referenced location 1: web/src/settings_preferences.ts:64  
Referenced location : web/src/settings_preferences.ts:64  

~~~text
[DOM text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 67 — Medium

**Rule:** `js/xss-through-exception`  
**Location:** `web/server/katex_server.ts:113`  
Exception text reinterpreted as HTML  
Security severity score: 6.1  
Referenced location 1: web/server/katex_server.ts:76  
Referenced location : web/server/katex_server.ts:76  

~~~text
[Exception text](1) is reinterpreted as HTML without escaping meta-characters.
~~~

## Finding 68 — High

**Rule:** `js/incomplete-url-scheme-check`  
**Location:** `web/third/marked/lib/marked.cjs:1201`  
Incomplete URL scheme check  
Security severity score: 7.8  

~~~text
This check does not consider data:.
~~~

## Finding 69 — High

**Rule:** `js/regex-injection`  
**Location:** `web/src/compose_ui.ts:820`  
Regular expression injection  
Security severity score: 7.5  
Referenced location 1: web/src/compose_paste.ts:889  
Referenced location : web/src/compose_paste.ts:889  

~~~text
This regular expression is constructed from a [user-provided value](1).
~~~

## Finding 70 — High

**Rule:** `js/insecure-randomness`  
**Location:** `web/tests/lib/example_user.cjs:6`  
Insecure randomness  
Security severity score: 7.8  
Referenced location 1: web/tests/lib/example_user.cjs:6  
Referenced location : web/tests/lib/example_user.cjs:6  

~~~text
This uses a cryptographically insecure random number generated at [Math.random()](1) in a security context.
~~~

