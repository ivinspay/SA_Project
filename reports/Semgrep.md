# Zulip Semgrep scan report

**Revision** [f59fabadc7e9](https://github.com/zulip/zulip/commit/f59fabadc7e916d5095e98b83f13a37a7aaf2adc)

Semgrep Community Edition 1.188.0 ran 605 rules from `p/default` against 6,216 Git-tracked files. Semgrep reported parsing approximately 99.9% of scanned lines.

**Results** · 302 alerts · 0 critical · 73 high · 225 medium · 4 low.

## High-severity findings

Descriptions reproduce Semgrep’s alert messages. The report groups ERROR as high, WARNING and MEDIUM as medium, and INFO as low. Counts refer to scanner alerts. Confirming impact requires reviewing the flagged code.

| CWE mapping | Finding / rule | Vulnerability description | Severity | Alerts |
|---|---|---|---|---:|
| CWE-89 | `sqlalchemy-execute-raw-query` | Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option. | High | 49 |
| CWE-798 | `detected-generic-api-key` | Generic API Key detected | High | 8 |
| CWE-798 | `detected-aws-access-key-id-value` | AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file. | High | 7 |
| CWE-798 | `detected-heroku-api-key` | Heroku API Key detected | High | 6 |
| CWE-250 | `missing-user` | By not specifying a USER, a program in the container may run as 'root'. This is a security hazard. If an attacker can control a process running as root, they may have control over the container. Ensure that the last USER in a Dockerfile is a USER other than 'root'. | High | 1 |
| CWE-113 | `header-injection` | The $s3_hostname path parameter is added as a header in the response. This could allow an attacker to inject a newline and add a new header into the response. This is called HTTP response splitting. To fix, do not allow whitespace in the path parameter: '[^\s]+'. | High | 1 |
| CWE-776 | `use-defused-xmlrpc` | Detected use of xmlrpc. xmlrpc is not inherently safe from vulnerabilities. Use defusedxml.xmlrpc instead. | High | 1 |
| | **Total high-severity alerts** | | | **73** |

## Tool outputs

[Formatted findings](https://192.168.0.21:8765/findings?run=f59fabadc7e9-20261206T023141Z-VvKSTD) · [findings.json](https://192.168.0.21:8765/report?run=f59fabadc7e9-20261206T023141Z-VvKSTD&file=findings.json) · [findings.sarif](https://192.168.0.21:8765/report?run=f59fabadc7e9-20261206T023141Z-VvKSTD&file=findings.sarif)

The VM links require access to the review network. The source links below open the scanned revision on GitHub.

## Alert locations

<details>
<summary>High · 73 alerts</summary>

| Source location | Rule | CWE mapping |
|---|---|---|
| [analytics/lib/counts.py:269](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/analytics/lib/counts.py#L269) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [analytics/lib/counts.py:430](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/analytics/lib/counts.py#L430) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [corporate/views/installation_activity.py:251](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/corporate/views/installation_activity.py#L251) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [docs/production/deployment.md:120](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/docs/production/deployment.md#L120) | `detected-generic-api-key` | CWE-798 |
| [puppet/zulip/files/nginx/zulip-include-frontend/uploads-internal.conf:2](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/puppet/zulip/files/nginx/zulip-include-frontend/uploads-internal.conf#L2) | `header-injection` | CWE-113 |
| [puppet/zulip/files/postgresql/process_fts_updates:90](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/puppet/zulip/files/postgresql/process_fts_updates#L90) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [scripts/lib/supervisor.py:4](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/lib/supervisor.py#L4) | `use-defused-xmlrpc` | CWE-776 |
| [templates/zerver/integrations/hubot.md:23](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/integrations/hubot.md#L23) | `detected-generic-api-key` | CWE-798 |
| [templates/zerver/integrations/include/change-zulip-config-file.md:7](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/integrations/include/change-zulip-config-file.md#L7) | `detected-generic-api-key` | CWE-798 |
| [tools/setup/dev-vagrant-docker/Dockerfile:53](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/setup/dev-vagrant-docker/Dockerfile#L53) | `missing-user` | CWE-250 |
| [zerver/actions/presence.py:263](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/presence.py#L263) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/export.py:3119](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/export.py#L3119) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/migrate.py:36](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/migrate.py#L36) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/migrate.py:46](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/migrate.py#L46) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/migrate.py:53](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/migrate.py#L53) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/migrate.py:135](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/migrate.py#L135) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/migrate.py:137](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/migrate.py#L137) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/retention.py:125](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/retention.py#L125) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/user_groups.py:1080](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/user_groups.py#L1080) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/user_groups.py:1107](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/user_groups.py#L1107) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/user_message.py:108](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/user_message.py#L108) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/lib/user_topics.py:206](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/user_topics.py#L206) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0423_fix_email_gateway_attachment_owner.py:102](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0423_fix_email_gateway_attachment_owner.py#L102) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0423_fix_email_gateway_attachment_owner.py:143](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0423_fix_email_gateway_attachment_owner.py#L143) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:33](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L33) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:36](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L36) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:49](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L49) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:52](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L52) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0564_purge_nagios_messages.py:59](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0564_purge_nagios_messages.py#L59) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0564_purge_nagios_messages.py:66](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0564_purge_nagios_messages.py#L66) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0564_purge_nagios_messages.py:74](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0564_purge_nagios_messages.py#L74) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0564_purge_nagios_messages.py:79](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0564_purge_nagios_messages.py#L79) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0680_rename_general_chat_to_empty_string_topic.py:69](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0680_rename_general_chat_to_empty_string_topic.py#L69) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0696_rename_no_topic_to_empty_string_topic.py:69](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0696_rename_no_topic_to_empty_string_topic.py#L69) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0705_stream_subscriber_count_data_migration.py:44](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0705_stream_subscriber_count_data_migration.py#L44) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0772_clean_up_imageattachments.py:17](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0772_clean_up_imageattachments.py#L17) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0772_clean_up_imageattachments.py:43](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0772_clean_up_imageattachments.py#L43) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0782_delete_unused_anonymous_groups.py:106](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0782_delete_unused_anonymous_groups.py#L106) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0782_delete_unused_anonymous_groups.py:111](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0782_delete_unused_anonymous_groups.py#L111) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0782_delete_unused_anonymous_groups.py:116](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0782_delete_unused_anonymous_groups.py#L116) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py:135](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py#L135) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py:154](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py#L154) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0791_alter_archivedusermessage_user_profile_and_more.py:22](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0791_alter_archivedusermessage_user_profile_and_more.py#L22) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0793_alter_directmessagegroup_huddle_hash_and_more.py:21](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0793_alter_directmessagegroup_huddle_hash_and_more.py#L21) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:25](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py#L25) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:32](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py#L32) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:40](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py#L40) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py:54](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0794_alter_directmessagegroup_recipient_and_more.py#L54) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py:157](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py#L157) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py:176](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py#L176) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0810_delete_unused_anonymous_groups.py:105](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0810_delete_unused_anonymous_groups.py#L105) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0810_delete_unused_anonymous_groups.py:110](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0810_delete_unused_anonymous_groups.py#L110) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/migrations/0810_delete_unused_anonymous_groups.py:115](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0810_delete_unused_anonymous_groups.py#L115) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zerver/webhooks/heroku/fixtures/build_create.json:26](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/fixtures/build_create.json#L26) | `detected-aws-access-key-id-value` | CWE-798 |
| [zerver/webhooks/heroku/fixtures/build_create.json:26](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/fixtures/build_create.json#L26) | `detected-heroku-api-key` | CWE-798 |
| [zerver/webhooks/heroku/fixtures/build_update.json:37](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/fixtures/build_update.json#L37) | `detected-aws-access-key-id-value` | CWE-798 |
| [zerver/webhooks/heroku/fixtures/build_update.json:37](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/fixtures/build_update.json#L37) | `detected-heroku-api-key` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:12](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L12) | `detected-aws-access-key-id-value` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:12](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L12) | `detected-heroku-api-key` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:16](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L16) | `detected-aws-access-key-id-value` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:16](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L16) | `detected-heroku-api-key` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:46](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L46) | `detected-aws-access-key-id-value` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:46](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L46) | `detected-heroku-api-key` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:60](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L60) | `detected-aws-access-key-id-value` | CWE-798 |
| [zerver/webhooks/heroku/tests.py:60](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/heroku/tests.py#L60) | `detected-heroku-api-key` | CWE-798 |
| [zerver/webhooks/jotform/fixtures/response.multipart:8](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/jotform/fixtures/response.multipart#L8) | `detected-generic-api-key` | CWE-798 |
| [zerver/webhooks/jotform/fixtures/response_with_colon_comma_characters.multipart:8](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/jotform/fixtures/response_with_colon_comma_characters.multipart#L8) | `detected-generic-api-key` | CWE-798 |
| [zerver/webhooks/jotform/fixtures/screenshot_response.multipart:8](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/jotform/fixtures/screenshot_response.multipart#L8) | `detected-generic-api-key` | CWE-798 |
| [zerver/webhooks/openproject/fixtures/attachment_created.json:335](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/openproject/fixtures/attachment_created.json#L335) | `detected-aws-access-key-id-value` | CWE-798 |
| [zerver/webhooks/travis/fixtures/non_pull_request.json:14](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/travis/fixtures/non_pull_request.json#L14) | `detected-generic-api-key` | CWE-798 |
| [zerver/webhooks/travis/fixtures/pull_request.json:14](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/webhooks/travis/fixtures/pull_request.json#L14) | `detected-generic-api-key` | CWE-798 |
| [zerver/worker/user_activity.py:96](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/worker/user_activity.py#L96) | `sqlalchemy-execute-raw-query` | CWE-89 |
| [zilencer/lib/remote_counts.py:75](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zilencer/lib/remote_counts.py#L75) | `sqlalchemy-execute-raw-query` | CWE-89 |

</details>

<details>
<summary>Medium · 225 alerts</summary>

| Source location | Rule | CWE mapping |
|---|---|---|
| [corporate/views/remote_billing_page.py:77](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/corporate/views/remote_billing_page.py#L77) | `no-csrf-exempt` | CWE-352 |
| [corporate/views/webhook.py:15](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/corporate/views/webhook.py#L15) | `no-csrf-exempt` | CWE-352 |
| [locale/fa/translations.json:489](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/locale/fa/translations.json#L489) | `contains-bidirectional-characters` | CWE-94 |
| [pnpm-workspace.yaml:1](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/pnpm-workspace.yaml#L1) | `pnpm-block-exotic-sub-dependencies` | CWE-829 |
| [pnpm-workspace.yaml:1](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/pnpm-workspace.yaml#L1) | `pnpm-trust-policy` | CWE-829 |
| [pnpm-workspace.yaml:4](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/pnpm-workspace.yaml#L4) | `pnpm-minimum-release-age` | CWE-829 |
| [puppet/kandra/files/statuspage-pusher:30](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/puppet/kandra/files/statuspage-pusher#L30) | `httpsconnection-detected` | CWE-295 |
| [puppet/kandra/files/weblate_exporter:32](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/puppet/kandra/files/weblate_exporter#L32) | `dynamic-urllib-use-detected` | CWE-939 |
| [puppet/zulip/lib/puppet/functions/get_django_setting_slow.rb:20](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/puppet/zulip/lib/puppet/functions/get_django_setting_slow.rb#L20) | `dangerous-exec` | CWE-94 |
| [pyproject.toml:350](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/pyproject.toml#L350) | `uv-missing-dependency-cooldown` | CWE-829 |
| [scripts/lib/puppet_cache.py:31](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/lib/puppet_cache.py#L31) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [scripts/lib/puppet_cache.py:68](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/lib/puppet_cache.py#L68) | `dynamic-urllib-use-detected` | CWE-939 |
| [scripts/lib/puppet_cache.py:84](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/lib/puppet_cache.py#L84) | `dynamic-urllib-use-detected` | CWE-939 |
| [scripts/lib/setup_path.py:23](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/lib/setup_path.py#L23) | `exec-detected` | CWE-95 |
| [scripts/lib/zulip_tools.py:386](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/lib/zulip_tools.py#L386) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [scripts/lib/zulip_tools.py:459](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/lib/zulip_tools.py#L459) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [templates/confirmation/confirm_preregistrationuser.html:16](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/confirmation/confirm_preregistrationuser.html#L16) | `django-no-csrf-token` | CWE-352 |
| [templates/confirmation/redirect_to_post.html:23](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/confirmation/redirect_to_post.html#L23) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/billing/remote_billing_server_deactivate.html:25](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/billing/remote_billing_server_deactivate.html#L25) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/current_plan_forms_support.html:1](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/current_plan_forms_support.html#L1) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/current_plan_forms_support.html:13](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/current_plan_forms_support.html#L13) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/current_plan_forms_support.html:23](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/current_plan_forms_support.html#L23) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/next_plan_details.html:21](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/next_plan_details.html#L21) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/next_plan_forms_support.html:2](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/next_plan_forms_support.html#L2) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/next_plan_forms_support.html:16](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/next_plan_forms_support.html#L16) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/realm_details.html:101](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/realm_details.html#L101) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/realm_details.html:109](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/realm_details.html#L109) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/realm_details.html:125](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/realm_details.html#L125) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/realm_details.html:140](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/realm_details.html#L140) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/realm_details.html:157](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/realm_details.html#L157) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/realm_details.html:166](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/realm_details.html#L166) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/realm_details.html:244](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/realm_details.html#L244) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/remote_server_support.html:158](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/remote_server_support.html#L158) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/remote_server_support.html:168](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/remote_server_support.html#L168) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/sponsorship_discount_forms.html:1](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/sponsorship_discount_forms.html#L1) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/sponsorship_discount_forms.html:54](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/sponsorship_discount_forms.html#L54) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/sponsorship_forms_support.html:2](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/sponsorship_forms_support.html#L2) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/sponsorship_forms_support.html:14](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/sponsorship_forms_support.html#L14) | `django-no-csrf-token` | CWE-352 |
| [templates/corporate/support/support.html:54](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/corporate/support/support.html#L54) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/accounts_send_confirm.html:28](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/accounts_send_confirm.html#L28) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/accounts_send_confirm.html:37](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/accounts_send_confirm.html#L37) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/app/index.html:27](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/app/index.html#L27) | `missing-integrity` | CWE-353 |
| [templates/zerver/app/index.html:283](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/app/index.html#L283) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/create_realm/create_demo_realm.html:18](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/create_realm/create_demo_realm.html#L18) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/create_user/accounts_home.html:57](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/create_user/accounts_home.html#L57) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/development/dev_login.html:99](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/development/dev_login.html#L99) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/development/dev_login.html:111](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/development/dev_login.html#L111) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/development/dev_login.html:114](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/development/dev_login.html#L114) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/development/dev_login.html:117](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/development/dev_login.html#L117) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/email.html:20](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/email.html#L20) | `template-autoescape-off` | CWE-79 |
| [templates/zerver/find_account.html:48](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/find_account.html#L48) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/login.html:149](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/login.html#L149) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/marketing_nav.html:182](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/marketing_nav.html#L182) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/marketing_nav.html:348](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/marketing_nav.html#L348) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/portico-header-dropdown.html:15](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/portico-header-dropdown.html#L15) | `django-no-csrf-token` | CWE-352 |
| [templates/zerver/slack_import.html:146](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/templates/zerver/slack_import.html#L146) | `django-no-csrf-token` | CWE-352 |
| [tools/droplets/create.py:48](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/droplets/create.py#L48) | `dynamic-urllib-use-detected` | CWE-939 |
| [tools/droplets/create.py:62](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/droplets/create.py#L62) | `dynamic-urllib-use-detected` | CWE-939 |
| [tools/droplets/create.py:81](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/droplets/create.py#L81) | `dynamic-urllib-use-detected` | CWE-939 |
| [tools/lib/provision.py:371](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/lib/provision.py#L371) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [tools/notify-if-api-docs-changed:39](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/notify-if-api-docs-changed#L39) | `dynamic-urllib-use-detected` | CWE-939 |
| [web/icons/template.hbs:5](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/icons/template.hbs#L5) | `template-explicit-unescape` | CWE-79 |
| [web/src/compose_paste.ts:681](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/compose_paste.ts#L681) | `detect-non-literal-regexp` | CWE-1333 |
| [web/src/localstorage.ts:79](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/localstorage.ts#L79) | `detect-non-literal-regexp` | CWE-1333 |
| [web/src/localstorage.ts:79](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/localstorage.ts#L79) | `detect-non-literal-regexp` | CWE-1333 |
| [web/src/portico/signup.ts:156](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/portico/signup.ts#L156) | `raw-html-concat` | CWE-79 |
| [web/src/typeahead.ts:290](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/typeahead.ts#L290) | `detect-non-literal-regexp` | CWE-1333 |
| [web/src/typeahead.ts:293](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/typeahead.ts#L293) | `detect-non-literal-regexp` | CWE-1333 |
| [web/src/util.ts:312](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/util.ts#L312) | `detect-non-literal-regexp` | CWE-1333 |
| [web/src/util.ts:312](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/src/util.ts#L312) | `detect-non-literal-regexp` | CWE-1333 |
| [web/templates/channel_message_link.hbs:8](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/channel_message_link.hbs#L8) | `template-explicit-unescape` | CWE-79 |
| [web/templates/channel_message_link.hbs:18](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/channel_message_link.hbs#L18) | `template-explicit-unescape` | CWE-79 |
| [web/templates/dialog_widget.hbs:8](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/dialog_widget.hbs#L8) | `template-explicit-unescape` | CWE-79 |
| [web/templates/dialog_widget.hbs:21](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/dialog_widget.hbs#L21) | `template-explicit-unescape` | CWE-79 |
| [web/templates/dialog_widget.hbs:33](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/dialog_widget.hbs#L33) | `template-explicit-unescape` | CWE-79 |
| [web/templates/empty_feed_notice.hbs:2](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/empty_feed_notice.hbs#L2) | `template-explicit-unescape` | CWE-79 |
| [web/templates/empty_feed_notice.hbs:18](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/empty_feed_notice.hbs#L18) | `template-explicit-unescape` | CWE-79 |
| [web/templates/favicon.svg.hbs:7](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/favicon.svg.hbs#L7) | `template-explicit-unescape` | CWE-79 |
| [web/templates/inbox_view/inbox_row.hbs:18](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/inbox_view/inbox_row.hbs#L18) | `template-explicit-unescape` | CWE-79 |
| [web/templates/markdown_help.hbs:17](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/markdown_help.hbs#L17) | `template-explicit-unescape` | CWE-79 |
| [web/templates/markdown_help.hbs:19](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/markdown_help.hbs#L19) | `template-explicit-unescape` | CWE-79 |
| [web/templates/markdown_help.hbs:20](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/markdown_help.hbs#L20) | `template-explicit-unescape` | CWE-79 |
| [web/templates/markdown_help.hbs:20](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/markdown_help.hbs#L20) | `template-explicit-unescape` | CWE-79 |
| [web/templates/navbar_icon_and_title.hbs:10](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/navbar_icon_and_title.hbs#L10) | `template-explicit-unescape` | CWE-79 |
| [web/templates/print_info_overlay.hbs:4](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/print_info_overlay.hbs#L4) | `template-explicit-unescape` | CWE-79 |
| [web/templates/recent_view_row.hbs:30](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/recent_view_row.hbs#L30) | `template-explicit-unescape` | CWE-79 |
| [web/templates/recent_view_row.hbs:57](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/recent_view_row.hbs#L57) | `template-explicit-unescape` | CWE-79 |
| [web/templates/recipient_row.hbs:36](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/recipient_row.hbs#L36) | `template-explicit-unescape` | CWE-79 |
| [web/templates/recipient_row.hbs:97](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/recipient_row.hbs#L97) | `template-explicit-unescape` | CWE-79 |
| [web/templates/recipient_row.hbs:123](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/recipient_row.hbs#L123) | `template-explicit-unescape` | CWE-79 |
| [web/templates/search_list_item.hbs:4](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/search_list_item.hbs#L4) | `template-explicit-unescape` | CWE-79 |
| [web/templates/search_list_item.hbs:11](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/search_list_item.hbs#L11) | `template-explicit-unescape` | CWE-79 |
| [web/templates/settings/admin_linkifier_list.hbs:9](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/settings/admin_linkifier_list.hbs#L9) | `template-explicit-unescape` | CWE-79 |
| [web/templates/single_message.hbs:25](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/single_message.hbs#L25) | `template-explicit-unescape` | CWE-79 |
| [web/templates/topic_link.hbs:8](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/topic_link.hbs#L8) | `template-explicit-unescape` | CWE-79 |
| [web/templates/topic_link.hbs:18](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/templates/topic_link.hbs#L18) | `template-explicit-unescape` | CWE-79 |
| [web/third/marked/lib/marked.cjs:321](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/third/marked/lib/marked.cjs#L321) | `detect-non-literal-regexp` | CWE-1333 |
| [web/third/marked/lib/marked.cjs:1478](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/third/marked/lib/marked.cjs#L1478) | `detect-non-literal-regexp` | CWE-1333 |
| [web/third/marked/lib/marked.cjs:1478](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/web/third/marked/lib/marked.cjs#L1478) | `detect-non-literal-regexp` | CWE-1333 |
| [zerver/actions/message_flags.py:35](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/message_flags.py#L35) | `avoid-query-set-extra` | CWE-89 |
| [zerver/actions/message_flags.py:53](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/message_flags.py#L53) | `avoid-query-set-extra` | CWE-89 |
| [zerver/actions/message_flags.py:101](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/message_flags.py#L101) | `avoid-query-set-extra` | CWE-89 |
| [zerver/actions/message_flags.py:151](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/message_flags.py#L151) | `avoid-query-set-extra` | CWE-89 |
| [zerver/actions/message_flags.py:237](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/message_flags.py#L237) | `avoid-query-set-extra` | CWE-89 |
| [zerver/actions/message_flags.py:250](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/message_flags.py#L250) | `avoid-query-set-extra` | CWE-89 |
| [zerver/actions/user_settings.py:223](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/actions/user_settings.py#L223) | `unvalidated-password` | CWE-521 |
| [zerver/data_import/slack.py:1960](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/data_import/slack.py#L1960) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/data_import/slack.py:1971](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/data_import/slack.py#L1971) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/decorator.py:382](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/decorator.py#L382) | `no-csrf-exempt` | CWE-352 |
| [zerver/decorator.py:738](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/decorator.py#L738) | `no-csrf-exempt` | CWE-352 |
| [zerver/decorator.py:802](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/decorator.py#L802) | `no-csrf-exempt` | CWE-352 |
| [zerver/decorator.py:984](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/decorator.py#L984) | `no-csrf-exempt` | CWE-352 |
| [zerver/forms.py:438](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/forms.py#L438) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/forms.py:457](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/forms.py#L457) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/forms.py:552](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/forms.py#L552) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/lib/bot_config.py:70](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/bot_config.py#L70) | `non-literal-import` | CWE-706 |
| [zerver/lib/bot_lib.py:38](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/bot_lib.py#L38) | `non-literal-import` | CWE-706 |
| [zerver/lib/cache.py:179](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L179) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:497](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L497) | `avoid-pickle` | CWE-502 |
| [zerver/lib/cache.py:1103](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1103) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:1107](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1107) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:1111](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1111) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:1131](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1131) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:1139](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1139) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:1143](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1143) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:1161](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1161) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache.py:1424](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache.py#L1424) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/cache_invalidation_buffer.py:168](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache_invalidation_buffer.py#L168) | `avoid-pickle` | CWE-502 |
| [zerver/lib/cache_invalidation_buffer.py:186](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/cache_invalidation_buffer.py#L186) | `avoid-pickle` | CWE-502 |
| [zerver/lib/create_user.py:146](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/create_user.py#L146) | `unvalidated-password` | CWE-521 |
| [zerver/lib/email_notifications.py:309](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/email_notifications.py#L309) | `explicit-unescape-with-markup` | CWE-79 |
| [zerver/lib/email_notifications.py:331](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/email_notifications.py#L331) | `explicit-unescape-with-markup` | CWE-79 |
| [zerver/lib/integrations.py:376](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/integrations.py#L376) | `no-csrf-exempt` | CWE-352 |
| [zerver/lib/logging_util.py:88](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/logging_util.py#L88) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/lib/message.py:884](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/message.py#L884) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/message.py:932](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/message.py#L932) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/message.py:1468](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/message.py#L1468) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/narrow.py:237](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/narrow.py#L237) | `avoid-raw-sql` | CWE-89 |
| [zerver/lib/narrow.py:690](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/narrow.py#L690) | `avoid-raw-sql` | CWE-89 |
| [zerver/lib/narrow.py:699](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/narrow.py#L699) | `avoid-raw-sql` | CWE-89 |
| [zerver/lib/narrow.py:709](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/narrow.py#L709) | `avoid-raw-sql` | CWE-89 |
| [zerver/lib/narrow.py:747](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/narrow.py#L747) | `avoid-raw-sql` | CWE-89 |
| [zerver/lib/push_notifications.py:301](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/push_notifications.py#L301) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/lib/push_notifications.py:646](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/push_notifications.py#L646) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/lib/push_notifications.py:1177](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/push_notifications.py#L1177) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/push_notifications.py:1617](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/push_notifications.py#L1617) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/lib/push_registration.py:119](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/push_registration.py#L119) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/lib/query_helpers.py:26](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/query_helpers.py#L26) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/response.py:90](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/response.py#L90) | `direct-use-of-httpresponse` | CWE-79 |
| [zerver/lib/rest.py:117](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/rest.py#L117) | `no-csrf-exempt` | CWE-352 |
| [zerver/lib/sessions.py:26](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/sessions.py#L26) | `non-literal-import` | CWE-706 |
| [zerver/lib/singleton_bmemcached.py:72](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/singleton_bmemcached.py#L72) | `avoid-pickle` | CWE-502 |
| [zerver/lib/singleton_bmemcached.py:83](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/singleton_bmemcached.py#L83) | `avoid-pickle` | CWE-502 |
| [zerver/lib/streams.py:422](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/streams.py#L422) | `dangerous-globals-use` | CWE-96 |
| [zerver/lib/streams.py:432](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/streams.py#L432) | `dangerous-globals-use` | CWE-96 |
| [zerver/lib/templates.py:55](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/templates.py#L55) | `filter-with-is-safe` | CWE-79 |
| [zerver/lib/templates.py:97](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/templates.py#L97) | `filter-with-is-safe` | CWE-79 |
| [zerver/lib/templates.py:194](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/templates.py#L194) | `avoid-mark-safe` | CWE-79 |
| [zerver/lib/templates.py:196](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/templates.py#L196) | `avoid-mark-safe` | CWE-79 |
| [zerver/lib/test_cache_backends.py:63](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/test_cache_backends.py#L63) | `avoid-pickle` | CWE-502 |
| [zerver/lib/test_cache_backends.py:74](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/test_cache_backends.py#L74) | `avoid-pickle` | CWE-502 |
| [zerver/lib/test_cache_backends.py:105](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/test_cache_backends.py#L105) | `avoid-pickle` | CWE-502 |
| [zerver/lib/test_classes.py:1360](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/test_classes.py#L1360) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/test_classes.py:1368](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/test_classes.py#L1368) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/users.py:270](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/users.py#L270) | `avoid-query-set-extra` | CWE-89 |
| [zerver/lib/webhooks/common.py:276](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/lib/webhooks/common.py#L276) | `non-literal-import` | CWE-706 |
| [zerver/management/commands/change_password.py:69](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/management/commands/change_password.py#L69) | `unvalidated-password` | CWE-521 |
| [zerver/management/commands/export_search.py:309](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/management/commands/export_search.py#L309) | `avoid-query-set-extra` | CWE-89 |
| [zerver/migrations/0032_verify_all_medium_avatar_images.py:22](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0032_verify_all_medium_avatar_images.py#L22) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/migrations/0177_user_message_add_and_index_is_private_flag.py:30](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0177_user_message_add_and_index_is_private_flag.py#L30) | `avoid-query-set-extra` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:33](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L33) | `formatted-sql-query` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:36](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L36) | `formatted-sql-query` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:49](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L49) | `formatted-sql-query` | CWE-89 |
| [zerver/migrations/0531_convert_most_ids_to_bigints.py:52](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0531_convert_most_ids_to_bigints.py#L52) | `formatted-sql-query` | CWE-89 |
| [zerver/migrations/0544_copy_avatar_images.py:50](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0544_copy_avatar_images.py#L50) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py:31](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0790_backfill_update_recipient_type_of_personal_messages_to_dm_group.py#L31) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py:33](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/migrations/0798_remove_userprofile_recipient_and_personal_recipients.py#L33) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/models/clients.py:75](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/models/clients.py#L75) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/models/recipients.py:140](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/models/recipients.py#L140) | `insecure-hash-algorithm-sha1` | CWE-327 |
| [zerver/models/streams.py:353](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/models/streams.py#L353) | `avoid-query-set-extra` | CWE-89 |
| [zerver/models/users.py:999](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/models/users.py#L999) | `unvalidated-password` | CWE-521 |
| [zerver/views/auth.py:645](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L645) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/auth.py:825](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L825) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/views/auth.py:831](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L831) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/views/auth.py:1119](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L1119) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/auth.py:1163](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L1163) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/auth.py:1224](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L1224) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/auth.py:1335](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L1335) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/auth.py:1353](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/auth.py#L1353) | `direct-use-of-httpresponse` | CWE-79 |
| [zerver/views/development/cache.py:16](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/development/cache.py#L16) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/development/dev_login.py:65](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/development/dev_login.py#L65) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/development/dev_login.py:105](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/development/dev_login.py#L105) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/development/dev_login.py:145](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/development/dev_login.py#L145) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/development/registration.py:36](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/development/registration.py#L36) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/development/registration.py:57](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/development/registration.py#L57) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/development/registration.py:91](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/development/registration.py#L91) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/digest.py:31](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/digest.py#L31) | `direct-use-of-httpresponse` | CWE-79 |
| [zerver/views/documentation.py:307](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/documentation.py#L307) | `explicit-unescape-with-markup` | CWE-79 |
| [zerver/views/llms_txt.py:12](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/llms_txt.py#L12) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/read_receipts.py:73](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/read_receipts.py#L73) | `avoid-query-set-extra` | CWE-89 |
| [zerver/views/registration.py:574](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/registration.py#L574) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/views/report.py:17](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/report.py#L17) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/sentry.py:29](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/sentry.py#L29) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/streams.py:480](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/streams.py#L480) | `dangerous-globals-use` | CWE-96 |
| [zerver/views/streams.py:483](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/streams.py#L483) | `dangerous-globals-use` | CWE-96 |
| [zerver/views/tusd.py:323](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/tusd.py#L323) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/unsubscribe.py:74](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/unsubscribe.py#L74) | `no-csrf-exempt` | CWE-352 |
| [zerver/views/upload.py:275](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/upload.py#L275) | `direct-use-of-httpresponse` | CWE-79 |
| [zerver/views/upload.py:286](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/upload.py#L286) | `direct-use-of-httpresponse` | CWE-79 |
| [zerver/views/user_groups.py:107](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/user_groups.py#L107) | `dangerous-globals-use` | CWE-96 |
| [zerver/views/user_groups.py:109](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/user_groups.py#L109) | `dangerous-globals-use` | CWE-96 |
| [zerver/views/user_groups.py:204](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/user_groups.py#L204) | `dangerous-globals-use` | CWE-96 |
| [zerver/views/user_groups.py:207](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/user_groups.py#L207) | `dangerous-globals-use` | CWE-96 |
| [zerver/views/video_calls.py:662](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/views/video_calls.py#L662) | `no-csrf-exempt` | CWE-352 |
| [zerver/worker/deferred_work.py:65](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/worker/deferred_work.py#L65) | `python-logger-credential-disclosure` | CWE-532 |
| [zerver/worker/queue_processors.py:23](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/worker/queue_processors.py#L23) | `non-literal-import` | CWE-706 |
| [zerver/worker/queue_processors.py:33](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zerver/worker/queue_processors.py#L33) | `non-literal-import` | CWE-706 |
| [zilencer/auth.py:163](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zilencer/auth.py#L163) | `no-csrf-exempt` | CWE-352 |
| [zilencer/views.py:140](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zilencer/views.py#L140) | `no-csrf-exempt` | CWE-352 |
| [zilencer/views.py:183](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zilencer/views.py#L183) | `no-csrf-exempt` | CWE-352 |
| [zilencer/views.py:217](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zilencer/views.py#L217) | `no-csrf-exempt` | CWE-352 |
| [zilencer/views.py:354](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zilencer/views.py#L354) | `no-csrf-exempt` | CWE-352 |
| [zilencer/views.py:782](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zilencer/views.py#L782) | `python-logger-credential-disclosure` | CWE-532 |
| [zproject/backends.py:1247](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zproject/backends.py#L1247) | `python-logger-credential-disclosure` | CWE-532 |
| [zproject/jinja2/__init__.py:23](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/zproject/jinja2/__init__.py#L23) | `direct-use-of-jinja2` | CWE-79 |

</details>

<details>
<summary>Low · 4 alerts</summary>

| Source location | Rule | CWE mapping |
|---|---|---|
| [scripts/reload-clients:51](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/scripts/reload-clients#L51) | `request-session-with-http` | CWE-319 |
| [tools/check-openapi.ts:70](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/check-openapi.ts#L70) | `unsafe-formatstring` | CWE-134 |
| [tools/lib/test_server.py:49](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/lib/test_server.py#L49) | `request-with-http` | CWE-319 |
| [tools/test-js-with-puppeteer:81](https://github.com/zulip/zulip/blob/f59fabadc7e916d5095e98b83f13a37a7aaf2adc/tools/test-js-with-puppeteer#L81) | `request-with-http` | CWE-319 |

</details>

