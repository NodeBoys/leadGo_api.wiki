#leadGo
跟隨車輛洗洗睡

##Create Team
###POST /teams

####POST:

```js
{
	name: 'aaa',
	leader: sokect.id
}
```

####sucess:

```js


{
	data: {
		_id: objectId,
		name: 'aaa',
		leader: sokect.id,
		members:[]
	}
}

```

####if error:

```js
{
	error: 'error message'

}

```

##Add Team
###POST /teams/join
####POST:

```js
{
	name: 'aaa',
	sokectId: sokect.id
}
```

####success:

```js
{
	data: {
		_id: objectId,
		name: 'aaa',
		leader: sokect.id,
		members:['sokectId']
	}
}
```

####if error:

```js
{
	error: 'error message'
}
```

##Leave Team
###POST /teams/:teamId
####POST:

```js
{
	sokectId: sokect.id
}
```

####success:

```js
{
	data: {
		_id: objectId
		name: 'aaa',
		leader: sokect.id,
		members:['sokectId']
	}
}
```

####if error:

```js
{
	error: 'error message'
}
```