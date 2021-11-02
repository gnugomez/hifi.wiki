# Welcome to the HIFI wiki! 📖
This is an open-source PHP framework where you will be able to implement any kind of frontend app or backend rest API to develop fast and robust apps, it will implement some rich features from other frameworks but the initial proposal is to keep it simple and lightning-fast ⚡️. All this with the greatest software engineering to let distribute your app efficiently. 

## Folder structure

```
├── apps
│   ├── admin
│   │   └── Module.php
│   ├── frontend
│   │   ├── Module.php
│   │   ├── templates
│   │   │   ├── footer.twig
│   │   │   └── head.twig
│   │   └── views
│   │       ├── auth
│   │       │   ├── controllers
│   │       │   │   ├── Login.php
│   │       │   │   └── Register.php
│   │       │   ├── login.twig
│   │       │   └── register.twig
│   │       └── home
│   │           ├── controllers
│   │           │   └── Home.php
│   │           └── home.twig
│   └── shared
│       ├── classes
│       │   ├── Core.php
│       │   ├── Database.php
│       │   ├── Router.php
│       │   └── Session.php
│       ├── config
│       │   ├── middlewares.php
│       │   └── settings.php
│       ├── includes
│       │   └── common.php
│       ├── providers
│       │   ├── Component.php
│       │   ├── Module.php
│       │   └── Service.php
│       └── services
│           ├── Auth
│           │   ├── Application
│           │   ├── Domain
│           │   └── Infrastructure
│           ├── Auth.php
│           └── Content.php
├── public
│   ├── assets
│   │   ├── img
│   │   └── scss
│   │       └── theme.scss
│   ├── dist
│   │   └── assets
│   │       └── css
│   │           └── theme.css
│   ├── index.php
│   └── load.php
├── composer.json
├── composer.lock
├── package.json
├── postcss.config.js
├── sample.env
└── tailwind.config.js
```