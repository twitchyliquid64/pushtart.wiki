

## Command reference

#### List all tarts on the system

This command also prints their configuration.

```shell
ls-tarts
```

#### Set the  name of your tart

```shell
edit-tart --tart <pushURL> --name "Tart Bob"
```

#### Start / Stop a tart

```shell
start-tart --tart <pushURL>
stop-tart --tart <pushURL>
```

#### Give tart management permissions to other users

By default, only the user who created a tart can edit/start/stop it. Give access to other users to allow them to run these commands.

```shell
tart-add-owner --tart <pushURL> --username <username>
tart-remove-owner --tart <pushURL> --username <username>
```

#### Make the tart log its stdout/stderr

```shell
edit-tart --tart <pushURL> --log-stdout yes
edit-tart --tart <pushURL> --log-stdout no
```


#### Set/delete a tart's environment variables.

When a tart runs, it runs with these environment variables set.

```shell
edit-tart --tart <pushURL> --set-env "variable_name=variable_value"
edit-tart --tart <pushURL> --delete-env "variable_name"
```

#### Reparse the tart's `tartconfig` file.

If environment variables have changed and your tarts `tartconfig` file makes use of them, you may wish to re-execute all of the commands.

```shell
digest-tartconfig --tart <pushURL>
```

#### Setup a tart to automatically restart when it stops

Always specify a reasonable lull-period - this will prevent resource wastage if your tart is stuck in a crashloop.

```shell
tart-restart-mode --tart <pushURL> --enabled yes/no --lull-period <seconds>
```
