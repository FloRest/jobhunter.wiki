# Search parameters

Basic usage

```
/[entity]?[key]=[value]
```


In order to search for the term "Javascript" in "skills", you just call

```
/[entity]?skills=javascript
```

If you want to search for "Javascript" AND "C#" on skills

```
/[entity]?skills=javascript,c#
```

If you want to search for "Javascript" OR "C#", you can use the operator **"~="**

```
/[entity]?skills~=javascript,c#
```

You can filter with more parameters like this
```
/resumes?skills~=javascript,c#&name!=Romuald&languages=French
```

This should search for resume containing either Javascript or C# in skill, with person not named "Romuald" but speaking French.

# Special keys

Some keys in search are special

## q

q is "search in all keys" query.

```
/resumes?q=Javascript
```
_This should return all resumes with Javascript somewhere._

## limit

limit is used to interact with max documents returned.

```
/resumes?q=Javascript&limit=1
```
_This should return the first resume with Javascript somewhere._

## start

start is used to set the first object index to return. Most of the time, used with limit for pagination

```
/resumes?q=Javascript&limit=1&start=1
```
_This should return the first resume found (but skipping the first one found) with Javascript somewhere._

## range

range is used to search for a range value.
**You MUST provide two others key when used:**
* **from**(gte): The min or equal value for range
* **to**(lt): The max (not included) value for range

```
/resume?range=age&from=2&to=3
```
_This should return resume with 2 >= age < 3._