[Merged partials](https://github.com/Juicy/imported-template/wiki/Merged-partials) are very useful for networking optimization, but sometimes individual partials does not share the same JSON view-model, and you cannot bind merged HTML code with single JSON object.

`imported-template` comes with additional small feature to solve also this problem.

Consider, two partials with related view-models:
**provider1.html**
```html
<!-- Partail 1 -->
<template>
  <script>console.log("partial 1 stamped")</script>
  <h1>Hello {{name}}!</h1>
</template>
```
**JSONview model**
```js
{
  username: "Tomek"
}
</template>
```
**partial2.html**
```html
<!-- Partail 2 -->
<link rel="import" href="gh-activity.html">
<template>
  <gh-activity username="{{username}}"></gh-activity>
</template>
```
**JSONview model**
```js
{
  username: "tomalec"
}
</template>
```

To reduce networking overhead html files get concatenated.
But to distinguish apps, you can profile concatenating tool, to wrap each output with simple:
```html
<imported-template-scope scope="namespace">...</imported-template-scope>
```
So it will look like:
**partial.html**
```html

<imported-template-scope scope="vendor">
	<!-- Partail 1 -->
	<template>
	  <script>console.log("partial 1 stamped")</script>
	  <h1>Hello {{name}}!</h1>
	</template>
</imported-template-scope>
<imported-template-scope scope="github">
	<!-- Partail 2 -->
	<link rel="import" href="gh-activity.html">
	<template>
	  <gh-activity username="{{username}}"></gh-activity>
	</template>
</imported-template-scope>
```


You can import it easily with:
```html
<template is="imported-template" content="partial.html" id="mergedTempl"></template>
```
with view-model namespaced accordingly
```js
document.getElementById("mergedTempl").model={
  vendor: {
    username: "Tomek"
  },
  github:{
    username: "tomalec"
  }
}
```
 