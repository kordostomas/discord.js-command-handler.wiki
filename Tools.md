# Tools Methods

- [Server](#server)

# Server

## Variable:
```javascript
   cmdhandler.getServer(id)
```

## Methods:

### getId()

```javascript
   cmdhandler.getServer(id).getId()
```
Returns id

### getName()

```javascript
   cmdhandler.getServer(id).getName()
```
Returns name

### getUserCount(options)

```javascript
   //default options: 
   var options = {
        "users": true,
        "bots": true,
        "onlineOnly": false
    }
   cmdhandler.getServer(id).getUserCount(options)
```
Returns number of users

## Properties:
- `id` - id passed in
- `handler` - handler executing `getServer()` method
- `guild` - guild got from id