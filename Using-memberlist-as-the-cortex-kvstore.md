# Dedicated memberlist headless service
From version 0.5.0 onwards the cortex-helm-chart automatically creates a memberlist headless service.
To use it, simply configure this in your cortex config.
 
```yaml
# values.yml
config:
  memberlist:
    join_members: 
    - cortex-memberlist
```