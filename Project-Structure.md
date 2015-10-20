This project has two available structures:
 - [MVC](#mvc-structure)
 - [Modules](#modular)

#### MVC Structure

The elements in the client and server application are split per component type.
The Angular client will have: controller, directives, services and filters.
On the server, the components will be split into: models, views and controller.

This is not recommended for larger projects as the difficulty of finding the components in the bundle will be harder as the project grows.

```
├── gulp_tasks              - Gulp task functions, split by functionality: styles.js, server.js, etc.
│
├── public
│   ├── app                 - All of our app specific components go in here
│   │     ├── controllers   - The application specific Angular Controllers
│   │     │
│   │     ├── directives    - The application specific Angular Directives
│   │     │
│   │     ├── services      - The application specific Angular Services and Factories
│   │     │
│   │     └── filters       - The application specific Angular Filters
│   │
│   ├── assets              - Custom assets: styles, images
│   │    ├── images         - Project related images
│   │    └── styles         - Style collection for the project
│   ├── template            - Template components: layout, header, footer, etc.
│   │
│   ├── partials            - Partials
│   │
│   └── vendor              - Vendor components: Bower installs
│
│
└── server
    ├── config              - Environment configuration folder
    │
    ├── controllers         - Server controllers
    │
    ├── models              - Server models (mongoose schemas, object models)
    │
    └── views               - Server rendered views
```

#### Modular Structure

This project structure divides the components per functionality.
Each module will contains only it's own functional elements.

```
├── gulp_tasks              - Gulp task functions, split by functionality: styles.js, server.js, etc.
│
├── public
│   ├── app                 - All of our app specific components go in here
│   │     └── Home          - Client application module that contains the controller, 
│   │                         services and all the other elements specific to this module
│   │
│   ├── assets              - Custom assets: styles, images
│   │    ├── images         - Project related images
│   │    └── styles         - Style collection for the project
│   ├── template            - Template components: layout, header, footer, etc.
│   │
│   ├── partials            - Partials
│   │
│   └── vendor              - Vendor components: Bower installs
│
│
└── server
    ├── config              - Environment configuration folder
    │
    └── Public              - Client application module that contains the controller, models and all the other elements specific to this module
```