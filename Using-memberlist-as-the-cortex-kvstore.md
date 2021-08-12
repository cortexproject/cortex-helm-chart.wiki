# Dedicated memberlist service
If you want to use hashicorp's memberlist as the kvstore, all you have to do is this.
The helm-chart automatically configures the rest

```yaml
# values.yml
config:
  memberlist:
    join_members: 
    - cortex-memberlist
```