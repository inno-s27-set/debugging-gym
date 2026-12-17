#

## Connecting to the university VM after creation

```
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no root@<vm-ip-address>
```

## Disable AI fatures

```
chat.disableAIFeatures: true
```

## TODO tree

- [ ] Use fanaticpythoner.better-todo-tree
- [ ] Fix problem on VS Code start

## Scope

- Dependabot, renovate bot
- GitHub Actions - which hypervisor runs, why KVM not supported
- authZ (authorization), authN (authentication)
