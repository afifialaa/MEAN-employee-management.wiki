## Overview

* Database: **MongoDB v5.0.2**
* ODM: **Mongoose v5.10.1**

* The user roles are specified in the _roles.js_ in the models folder.

In the production environment, the database is deployed on MongoDB Atlas.

## Connection
The connection strings of the database are located in the *.env* file and are set according to the environment the application is running in. 

```javascript
if(process.env.NODE_ENV == 'development'){
    mongoDB =  process.env.MONGODB_DEV;
}else if(process.env.NODE_ENV == 'testing'){
    mongoDB =  process.env.MONGODB_TEST;
}else if(process.env.NODE_ENV == 'production'){
    mongoDB =  process.env.MONGODB_PROD;
}
```


## Schema Design
### User
Check _user.model.js_ in models folder for more info.
    

```javascript
email: {
        type: String,
        required: true,
        unique: true,
        index: true,
        lowercase: true
    },
    password: {
        type: String,
        required: true
    },
    role: {
        type: String,
        enum: roles
    },
    resetPasswordToken: {
        type: string
    },
    resetPasswordExpire: {
        type: Date
    },
    tasks: [TaskSchema]
}
```
example





### Employee
Check _employee.model.js_ in models folder for more info.
    

```javascript
{
    first_name: {
        type: String,
        required: true,
        lowercase: true

    },
    last_name: {
        type: String,
        required: true,
        lowercase: true
    },
    email: {
        type: String,
        unique: true,
        required: true,
        lowercase: true
    },
    phone_number: {
        type:String,
        unique: true,
        required: true,
        lowercase: true
    },
    gender: {
        type:String,
        required: true,
    },
    job_title: {
        type:String,
        enum: jobs,
        required: true,
        lowercase: true
    },
    department: {
        type:String,
        required: false,
        lowercase: true
    },

    address: addressSchema,

    university: {
        type:String,
        required: false
    },

    contract: contractSchema,
}
```