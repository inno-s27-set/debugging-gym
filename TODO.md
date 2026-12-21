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

- [x] Consider switching to pytest - we'll be limited not by the stdlib but by what we supply in the verification image
- [x] revise the ADR-001
- [x] QR - use ISO 25010 for QR
- [ ] Use fanaticpythoner.better-todo-tree
- [ ] Fix problem on VS Code start when it connects to VM
- [ ] Dont' assume service images don't change
- [ ] Generate indices from frontmatter
- [ ] Which competencies we can't teach using this form?
- [ ] Use debugging gym to teach python

## Scope

- Dependabot, renovate bot
- GitHub Actions - which hypervisor runs, why KVM not supported
- authZ (authorization), authN (authentication)
