```javascript
{
	"name": { type: "string", minLength: 3 },
	"email": { type: "string", pattern: ['email'] },
	"secret": { type: "string", minLength: 6 },
	"phone": { type: "string", minLength: 3 },
	"company": {
		type: "object",
		properties: {
			"name": { type: "string", minLength: 3 },
			"address": { type: "string", minLength: 6 },
			"city": { type: "string", minLength: 3 },
			"country": { type: "string", minLength: 3 },
			"description": { type: "string", minLength: 3 },
			"website": { type: "string", minLength: 3 }
		}
	},
	"description": { type: "string", minLength: 3 },
	"requirements": { type: "array", items: { type: "string", minLength: 1 }},
	"price": {
		type: "object",
		properties: {
			"min": { type: "number", min: 1 },
			"max": { type: "number", min: 1 }
		}
	},
	"type": { type: "string", minLength: 1 }
}
```