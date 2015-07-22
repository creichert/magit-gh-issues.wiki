I prefer to separate my auth tokens into a separate file:

```
$ ls ~/.gitconfig*
/home/creichert/.gitconfig  /home/creichert/.gitconfig.local
```

```
$ cat ~/.gitconfig.local 
[github]
        user = creichert
        oauth-token = <TOKEN>
```

```
$ cat ~/.gitconfig
[include]
        path = ~/.gitconfig.local

...
```