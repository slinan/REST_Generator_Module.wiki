##V0.1 SPECIFICATION

"person" and "car" are example entities, used to represent the relationships inside the DB model. 
###Model without relationships. "car" and "person" are independent
```
{

	"version": "0.1",
	"data": {
		"person":{
			"dataType":"entity",
			"name":{
				"dataType":"text",
				"length":240, //Optional, DEFAULT = 250
				"null":true,  //Optional, DEFAULT = FALSE
				"blank":true  //Optional, DEFAULT = FALSE
			}
		},
		"car": {
			"dataType":"entity",
			"brand":{
				"dataType":"text",
				"length":240,
				"null":true,
				"blank":true
			}
		}
	}
}
```

###One to One relationship
```
{
	"version": "0.1",
	"data": {
		"person":{
			"dataType":"entity",
			"name":{
				"dataType":"text"
			},
			"car":{
				"dataType":"relatedEntity",
				"relationship":"composition", //Optional, OPTIONS: ["composition","aggregation"], DEFAULT = "composition" NOTE:"Composition implies CASCADE deletion in the DB"
				"bidirectional":true //Optional. If selected, "car" entity will be able to access "person". DEFAULT = false
			}
		},
		"car": {
			"dataType":"entity",
			"brand":{
				"dataType":"text"
			}
		}
	}
}
```


###OnetoMany and ManyToMany relationship

```
{
	"version": "0.1",
	"data": {
		"person":{
			"dataType":"entity",
			"name":{
				"dataType":"text"
			},
			"car":{
				"dataType":"relatedEntity",
				"relationship":"composition", //Optional, OPTIONS: ["composition","aggregation"], DEFAULT = "composition" NOTE:"Composition implies CASCADE deletion in the DB"
				"bidirectional":true, //Optional. If selected, "car" entity will be able to access "person". DEFAULT = false
				"cardinality":"oneToMany" //Optional, OPTIONS: ["oneToMany","manyToMany", "oneToOne"], DEFAULT = "oneToOne" 
		},
		"car": {
			"dataType":"entity",
			"brand":{
				"dataType":"text"
			}
		}
	}
}
```