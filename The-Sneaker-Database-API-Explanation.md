# The Sneaker Database

## API
[The Sneaker Database](https://thesneakerdatabase.com/about) is an API built to house a multitude of shoes of varying styles, brands and colors. The API was developed by TG4 solutions as a means of providing a more approachable database for developers since the StockX API isn't as easy to use.

## Usage

### Searching Shoes
Like most API's we need to fetch data from the server before we can begin digging through the JSON to narrow down to our desired endpoints. The following block of code is how you can use the API to call for a search of all vans shoes with a limit return of 100 items.

```
fetch('https://the-sneaker-database.p.rapidapi.com/sneakers?limit=100&brand=vans', {
    "method": "GET",
    "headers": {
        "x-rapidapi-host": "the-sneaker-database.p.rapidapi.com",
        "x-rapidapi-key": "your-api-key-here"
    }
})
```

While this is great, we run into a major problem of returning every single type of Vans shoe regardless of size, color, or even type. Say you wanted to specifically search for their classic slip-on shoes this would yield too many results and thus you'd likely not get what you wanted. To narrow down these results we could use the following code instead
```
fetch('https://the-sneaker-database.p.rapidapi.com/sneakers?limit=100&name=classic&brand=vans', {
    "method": "GET",
    "headers": {
        "x-rapidapi-host": "the-sneaker-database.p.rapidapi.com",
        "x-rapidapi-key": "your-api-key-here"
    }
})
```

With this slight alteration you've now pulled all Vans brand shoes with 'classic' in the name. Unfortunately that is still hundreds of shoes as we didn't specify color, size, or gender. To close this out, it's another two small additions to the API call to retrieve that data and call it a day! With this snippet we will have searched for a pair of classic Vans for men that are white.
```
fetch('https://the-sneaker-database.p.rapidapi.com/sneakers?limit=100&gender=men&colorway=white&name=classic&brand=vans', {
    "method": "GET",
    "headers": {
        "x-rapidapi-host": "the-sneaker-database.p.rapidapi.com",
        "x-rapidapi-key": "your-api-key-here"
    }
})
```

With this final call we are getting 425 items vs the 1,077 without specifying the shoes were wanting to be a classic white Vans shoe for me, and a whopping 11,360 before we'd even tacked on the "classic" qualifier. There are further ways to narrow down using the SKU or release year, but for now this introduction is just a basic way to greatly narrow down the results.
