# D3js

> [D3.js](https://d3js.org) is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.

## Grabbing the Data

The first thing that needs to be done when visualizing data is getting the data.

`d3-fetch` provides utility methods that will fetch data from a file and parses it into a Javascript Object.

d3-fetch is able to parse different file formats. including `.json` and `.csv` files.

I ran into some problems when fetching the data from the `.csv`, after some research I found out that I had to specify the delimiter.

To fetch the `.csv` data with `;` as a delimiter i used the next function.

```js
dsv(';', url, autoType, cleanParkingData).then(setData);
```

`autoType` is a function from d3 that transforms the type of values from the objects and makes them usable.

## Manipulating the Data

`cleanParkingData` is a function I wrote to transform and edit some values for rendering to the DOM

```js
const cleanParkingData = (d) => {
	cleanProvince(d);
	cleanUsage(d);
	d.id = +d.id;
	d.minimumHeightInMeters = +d.minimumHeightInMeters;
	d.latitude = +d.latitude;
	d.longitude = +d.longitude;
	d.capacity = +d.capacity;
	return d;
};
```

This functions replaces a value from `d.province` if there is one

```js
const cleanProvince = (d) => {
	if (!d.province) return;
	d.province = d.province.replace('Fryslân', 'Friesland');
	return d;
};
```

This Functions replaces the `d.usage` values with values I want to render to the dom

```js
const cleanUsage = (d) => {
	try {
		d.usage = d.usage
			.replace('park and ride', 'P+R Parkeerplaats')
			.replace('garage', 'Parkeergarage')
			.replace('terrain', 'Parkeerterrein');
		return d;
	} catch (error) {
		console.error(error);
	}

	return d;
};
```

### Formating the data

After manipulating and cleaning the data. I wanted to format the data by transforming some values, and remove some values that I didn't need.

`js formatData(data) `
