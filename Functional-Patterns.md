<h1>Functional Programming</h1>

In the course functional programming we'll learn to create visualisations from data. But first we had to learn how to clean and transform data. The dataset that is used in the exercise is a collection of survey data filled in by students from this course. With the skills learned from the exercise, a visualization will be made from external datasets. The dataset will be transformed using functional patterns offcourse.

**Table of content**

- [Functional Patterns](#functional-patterns)
- [Impure VS Pure Functions](#impure-vs-pure-functions)
  - [Impure Function](#impure-function)
  - [Pure Function](#pure-function)
- [Immutability VS Mutability](#immutability-vs-mutability)
- [Higher-order Functions](#higher-order-functions)
- [Function Composition](#function-composition)
  - [Modules & Utilities](#modules--utilities)
- [Resources](#resources)

## Functional Patterns

Functional Programming are collections of patterns and principles written wifth Javascript

> ### Intresting Functional Pattern

## Impure VS Pure Functions

### Impure Function

If a function returns something to the screen, or adds/changes data outside the scope of the function then it’s not pure.

```js
let number = 2;

function double() {
	number = number + number;
	return number;
}

square();

> This double() function changes the original number variable

```

### Pure Function

A Pure Function doesn't have side effects
We can call a pure function over and over again, and as long as the parameters are the same, it will always return the same value.

```js
function double(num) {
	return num + num;
}

double(2);

> This double() function returns a new value from its parameter.

```

## Immutability VS Mutability

```js
let data = ['hi', 'this', 'is', 'a', 'data', 'array'];
```

**Imutability:**
Returns new array based on `data` array

**Mutability:**
Modifies original `data` array

```js
if (imutability === true) {
	const newData = data.filter((d) => d === 'data');
	// returns ['hi', 'this', 'is', 'a', 'array'];
	// the original data array is not mutated
	console.log(data); // returns ['hi', 'this', 'is', 'a', 'data', 'array'];
} else if (mutability === true) {
	data.shift();
	// shift() removes first element of an array
	console.log(data); // returns ['this', 'is', 'a', 'data', 'array'];
}
```

## Higher-order Functions

> A higher order function is a function that takes another function as a parameter and/or returns another function.

Examples of Higher-order Functions are `map()`, `filter()` & `reduce()`.

In Javascript these types of functions are seen as `values` themselves. this makes it possible to assign them to variables.

I've used some of these functions to modify the parking data and to filter that data based on the `activeProvince`

I have used the `map()` function to create new objects with only values i need.

[This function can be found at `.formatters.jsx` ](https://github.com/GiovanniDw/frontend-applications/blob/d63dd90fdefba6ebf7263d0160ae9455d62fb161/src/helpers/formatters.jsx#L33)

```js
const formatData = (data) => {
	return data.map((d) => {
		return {
			id: d.id,
			name: d.name,
			province: d.province,
			usage: d.usage,
			city: d.city,
			latitude: d.latitude,
			longitude: d.longitude,
			capacity: d.capacity,
			minHeign: d.minimumHeightInMeters,
			active: false,
		};
	});
};
```

```js
const activeLocations = state.allLocations.filter((d) =>
					filterParkingByProvince(d, activeProvince)
```

[This function can be found at `.formatters.jsx` ](https://github.com/GiovanniDw/frontend-applications/blob/d63dd90fdefba6ebf7263d0160ae9455d62fb161/src/helpers/formatters.jsx#L78)

[`parkingReducer.jsx`](https://github.com/GiovanniDw/frontend-applications/blob/d63dd90fdefba6ebf7263d0160ae9455d62fb161/src/reducers/parkingReducer.jsx#L53)

```js
export const filterParkingByProvince = (d, filter) => d.province === filter;
```

## Function Composition

> Use smaller functions with a specific in/output. Use these functions to increase reusability. and compine multiple functions to build something complex.

### Modules & Utilities

For my project I've written some helper functions, these functions are reused in different files and functions.

The functions I've used and created can be found in the [Frontend-Applications Repo](https://github.com/GiovanniDw/frontend-applications/tree/main/)

```js
export const nestedData = (data) => {
	const nested = rollups(
		data,
		(v) => v.length,
		(d) => d.usage
	);
	return nested;
};

export const filterParkingByUsage = (d, filter) => d.usage === filter;
export const filterParkingByProvince = (d, filter) => d.province === filter;
export const filterParkingByCity = (d, filter) => d.city === filter;
export const resetParkingFilter = (d) => {
	d.active = false;
	return d;
};

export const provinceValue = (d) => d.province;
export const colorRange = [colors.darkBlue, colors.darkGray, colors.yellow];
```

## Resources

-   [cmda-tt](https://github.com/cmda-tt/course-20-21/tree/master/examples/functional-patterns) - cmda-tt/course-20-21/examples/functional-patterns
-   [Nested Software](https://nestedsoftware.com/2018/10/14/basic-functional-programming-patterns-in-javascript-49p2.53835.html) - Basic Functional Programming Patterns in JavaScript
