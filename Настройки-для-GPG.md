По умолчанию папка .gpg создаётся в домашей дириктории apache

Нужно изменить его эту домашнию директрию на корневую дирикторию приложения в /etc/passwd

## gpg (GnuPG) 2.1.18
В новой версии для получения ключей и шифрования нужно передавать passphrase

Для этого нужно добавить в комманду запуска этих процессов `--passphrase-fd n`. А так же включить режим `loopback` для pinentery:
<ol>
<li>
Добавить строки в ~/.gnupg/gpg.conf:

```
use-agent
pinentry-mode loopback
```
</li>
<li>
И в ~/.gnupg/gpg-agent.conf:

```
allow-loopback-pinentry
```
</li>
</ol>