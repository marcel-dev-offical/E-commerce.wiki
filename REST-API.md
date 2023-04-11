# REST API docs

## /api/v1/user/signup
Creates account with given data. Use example:
### axios
```
const data = {
    email: 'test@example.com',
    password: "p@ssw0rd",
    firstname: 'joe',
    lastname: 'doe',
    cart: [
        {
            productId: 1,
            amount: 2,
            checked: true
        },
        {
            productId: 3,
            amount: 8,
            checked: false
        }
    ]
}

axios.post('host/api/v1/user/signup', data)
```
***
## /api/v1/user/remove-account
Removes user account after sending credentials and JWT session token.
### axios
```
const data = {
    email: 'test@example.com',
    password: "p@ssw0rd",
}

const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/user/login', data, config)
```

***
## /api/v1/user/change-user-data
Replace user data (email, password, firstname, lastname and password) after passing password and JWT session token.
### axios
```
const data = {
    email: 'john.doenberg@example.com',
    oldPassword: "p@ssw0rd",
    newPassword: "passwd1234", // optional if not passed password will not change
    firstname: 'john',
    lastname: 'doenberg'
}

const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/user/change-user-data', data, config)
```
## /api/v1/user/update-cart
Overwrites cart of the user which JWT session takoen is passed.
### axios
```
const data = {
    newCart: [
        {
            productId: 3,
            amount: 8,
            checked: false
        }
    ]
}

const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/user/update-cart', data, config)
```
***
## /api/v1/user/buy
Buys product from cart or single offert and creates transaction betwen two parties.
### axios
```
const data = {
    list: [
        {
            productId: 0,
            amount: 6
        },
        {
            productId: 3,
            amount: 1
        }
    ],
    buyNow: false,
    firstname: 'Joe',
    lastname: 'Doe',
    country: PL,
    address: strasse,
    postcode: 91-381,
    phonenumber: 0 // 0 by defaut mean none
}

const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/user/buy', data, config)
```
***
## /api/v1/user/my-offers
Does not need external data. Will return offerts created by user which JWT token is send in request.
### axios
```
const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/user/my-offers', config)
```
******
## /api/v1/user/transactions/my-purchases
Does not need external data. Will return purchases of user which JWT token is send in request.
### axios
```
const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/user/transactions/my-offers', config)
```
******
## /api/v1/user/transactions/my-sales
Does not need external data. Will return sales of user which JWT token is send in request.
### axios
```
const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/user/transactions/my-sales', config)
```
******
## /api/v1/offer/add
Creates new offer according to sended data. Request(multipart/form-data) consist of json key with data and optional image with extesion od jpg jpeg or png.
### axios
```
const form = new FormData()

const json = {
    title: "poster",
    price: 20,
    quantity: 16,
    description: "It looks nice"
}

const image = document.querySelector('#image').files[0]

form.append('json', json)
if(image){
    form.append('image', image)
}

const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/offer/add', form, config)
```
******
## /api/v1/offer/remove
Removes given offer of user to which sended JWT token session belongs.
### axios
```
const data = {
    offerId = 1
}

const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/offer/remove', data, config)
```
******
## /api/v1/offer/change
Overwrites old offer. If you want to remove or change image as well you have to send imageChange value to true.
### axios
```
const form = new FormData()

const json = {
    title: "posters",
    price: 25,
    quantity: 32,
    description: "It looks very nice"
    imageChange: true
}

const image = document.querySelector('#image').files[0]

form.append('json', json)
if(image){
    form.append('image', image)
}

const config = {
    headers: {
        'x-access-tokens': 'token returned in login endpoint'
    }
}

axios.post('host/api/v1/offer/filter', form, config)
```
******
## /api/v1/offer/filter
Returns offers based on given parameters.
### axios
```
const data = {
    amount: 10, // default 16
    offset: 16, // default 0
    sortBy: 'buyCount', // ['id', 'price', 'title', 'buyCount'] default id
    order: 'asc' // (ascending, descending) default desc
}

axios.post('host/api/v1/offer/get', data)
```
******
## /api/v1/offer/get
Returns offers from list of offers id.
### axios
```
const data = {
    list: [1, 4, 16]
}

axios.post('host/api/v1/offer/get', data)
```
******