# LIKE query
### case sensitive .like
```python
items = await Model.query.where(Model.name.like(f'%{name}%')).gino.all()
```
### case insensitive .ilike
```python
items = await Model.query.where(Model.name.ilike(f'%{name}%')).gino.all()
```

# AND query
> can be achieved through chaining .where()
```python
items = await Model.query.where(Model.guild_id == guild_id).where(Model.name == name).gino.all()
```

# Ordering
```python
await Model.query.order_by(Model.column.asc()).gino.all()
await Model.query.order_by(Model.column.desc()).gino.all()

```

# UniqueConstraint Multiple Keys
Solved in Issue [python-gino:#669](https://github.com/python-gino/gino/issues/669)

`db.UniqueConstraint` has to be assigned to some variable for it to work.

```python
class User(db.Model):
    _guild_user_uniq = db.UniqueConstraint("user_id", "guild_id", name="guild_user")
```