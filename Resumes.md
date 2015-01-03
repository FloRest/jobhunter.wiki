```javascript
{
	"name": { type: "string", minLength: 3 },
	"lastName": { type: "string", minLength: 3 },
	"birthDate": { type: "date" },
	"email": { type: "string", pattern: ['email'] },
	"secret": { type: "string", minLength: 6 },
	"phone": { type: "string", minLength: 3, optional: true },
	"language": { type: "array", items: { type: "string" }, optional: true },
	"skills": { type: "array", items: { type: "string" }, optional: true },
	"experiences": { type: "array", items: { type: "string" }, optional: true },
	"hobbies": { type: "array", items: { type: "string" }, optional: true },
	"studies": { type: "array", items: { type: "string" }, optional: true },
	"diploms": { type: "array", items: { type: "string" }, optional: true },
	"countries": { type: "array", items: { type: "string" }, optional: true },
	"about": { type: "string", optional: true },
	"city": { type: "string", optional: true },
	"phone": { type: "string", optional: true },
}
```