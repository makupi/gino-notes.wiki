# LIKE query
```python
items = await Model.query.where(Model.name.like(f'%{name}%')).gino.all()
```

# AND query
> can be achieved through chaining .where()
```python
items = await Model.query.where(Model.guild_id == guild_id).where(Model.name == name).gino.all()
```