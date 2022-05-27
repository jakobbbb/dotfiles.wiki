# multiple ssh keys for GitLab

## `~/.ssh/config`

```
Host gitlab.com-key2
▸   HostName gitlab.com
▸   User git
▸   IdentityFile ~/.ssh/id_rsa_2
```
Note the added `-key2`.

## When cloning

`git clone git@gitlab.com-key2:user/repo.git`

## `.git/config`

```
[remote "origin"]
    url = git@gitlab.com-key2:user/repo.git
```

