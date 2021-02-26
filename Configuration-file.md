# Configuration file

## How to use a configuration file

To define the configuration file to use while running `rabbitmq-alert`:

```
rabbitmq-alert -c path/to/config.ini
```

If you omit this argument, the default configuration file will be used which resides in `/etc/rabbitmq-alert/config.ini`.

## How to create a configuration file

There is an example configuration file to use as a template in `/etc/rabbitmq-alert/config.ini.example` or,
if you have cloned this repository, in `rabbitmqalert/config/config.ini.example`.

Put your configuration file in `/etc/rabbitmq-alert/config.ini` if you wish to avoid defining the path everytime
`rabbitmq-alert` is ran.

## The sections

Below follows an explanation of all options that can be used in the configuration file.

### Server section

The management API connection options.

The section is leaded by the `[Server]` header.

All options are mandatory.

| Name             | Type of value        | Details
| ---------------- | -------------------- | ------------------------------------------------ |
| scheme           | string (http/https)  | The protocol scheme                              |
| host             | string               | The hostname or IP address                       |
| port             | string               | The port number                                  |
| host_alias       | string               | Server's friendly name to show on alerts         |
| username         | string               | The API account's username                       |
| password         | string               | The API account's password                       |
| vhost            | string               | The name of the vhost to inspect                 |
| queues           | string (comma-sep.)  | A list of comma-separated queue names to inspect |
| queues_discovery | boolean (True/False) | Enable auto-discovery of available queues        |
| check_rate       | numeric              | Frequency of conditions' check, in seconds       |

### Conditions section

The actual metrics to monitor and their threshold values.

The section is leaded by the `[Conditions]` header.

You can have different conditions per queue. For a `foo` queue, just add a `[Conditions:foo]`
section in your ini configuration file.

The following options optional. Have only those you need to monitor. Must be at least one!

| Name                       | Type of value | Details
| -------------------------- | ------------- | ----------------------------------------------------------- |
| ready_queue_size           | numeric       | The maximum allowed ready messages in the queue(s)          |
| unacknowledged_queue_size  | numeric       | The maximum allowed unacknowledged messages in the queue(s) |
| total_queue_size           | numeric       | The maximum allowed total messages in the queue(s)          |
| queue_consumers_connected  | numeric       | The minimum allowed consumers connected to the queue(s)     |
| consumers_connected        | numeric       | The minimum allowed consumers connected to the server       |
| open_connections           | numeric       | The minimum allowed open connections to the server          |
| nodes_running              | numeric       | The minimum allowed nodes running                           |
| node_memory_used           | numeric       | The maximum allowed memory used per node in MBs             |

### Email section

The configuration about sending alerts as email messages.

The section is leaded by the `[Email]` header.

The entire section is optional. But, if you wish to send email messages, all of the options are required.

| Name           | Type of value        | Details                                                                                              |
| -------------- | -------------------- | ---------------------------------------------------------------------------------------------------- |
| email_to       | string (comma-sep.)  | A list of comma-separated email addresses to send notifications to                                   |
| email_from     | string               | The sender address                                                                                   |
| email_subject  | string               | The subject format (must contain two "%s" as placeholders for the name and value the alert is about) |
| email_server   | string               | The hostname or IP address of the SMTP server                                                        |
| email_login    | string               | The SMTP account's username to login to the server (omit if same with `email_from`)                  |
| email_password | string               | The SMTP account's password to authenticate with the server                                          |
| email_ssl      | boolean (True/False) | Usage of SSL                                                                                         |

### Slack section

The configuration about sending alerts as Slack messages.

The section is leaded by the `[Slack]` header.

The whole section is optional. But, if you wish to send Slack messages, all of the options are required.

| Name           | Type of value | Details                                   |
| -------------- | ------------- | ----------------------------------------- |
| slack_url      | string        | The Slack hook URL                        |
| slack_channel  | string        | The Slack channel to send the messages to |
| slack_username | string        | Sender's Slack username                   |

### Telegram section

The configuration about sending alerts as Telegram messages.

The section is leaded by the `[Telegram]` header.

The whole section is optional. But, if you wish to send Telegram messages, all of the options are required.

| Name             | Type of value | Details              |
| ---------------- | ------------- | -------------------- |
| telegram_bot_id  | string        | The Telegram bot ID  |
| telegram_channel | string        | The Telegram channel |
