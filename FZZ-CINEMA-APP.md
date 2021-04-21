# DOCUMENTATION

Welcome to our cinemas wiki.

## Table of content:
1. [About The Cinema App](#asu)
    1.	[Description](#desc)
    2.	[Manual](#manual)
2. [Development info](#dev-info)
    1.	[Installation](#install)
    2.	[Running the application](#run)
    3.	[Code rules](#code-rules)
    4.	[Naming Convention](#naming)
    5.	[Testing](#tests)
    6.	[Pull Requests](#pr)
    7.	[Comments](#comments)
3. [Additional information and links](#bonus)
    1.	[Stack](#stack)
    2.	[Helpful links](#links)

## About The Cinema App<a name="asu"></a>

### Description<a name="desc"></a>

An app created to manage a group of cinemas all around the globe. You can check out our basic Figmas here: https://www.figma.com/file/psHqdh69rk7fJNRM1EAkNd/Cinema-FZZ?node-id=4412%3A3065

### Manual<a name="manual"></a>

Coming soon

## Development info<a name="dev-info"></a>

### Installation<a name="install"></a>

To install this application, you have to install Git and Node.js on your machine. After that use `git clone https://github.com/Front-znad-zatoki/super-farmer.git`, enter downloaded directory and use `npm i` in the main folder and then in the client folder to install application.

### Running application<a name="run"></a>

After you have installed the application, call start script or simply use `npm dev` in your command line in fullstack directory. Application will be available on 127.0.0.1:5000 (server) and 127.0.0.1:3000 (client)

### Code rules<a name="code-rules"></a>

Write your code in a clear and understandable way. Remember about Clean Code. Keep each component in a separate file. Maintain business logic in one folder when it comes to api.
When you add new method, add defining comment, so IDE can assist with method description. I.e.:
```
   /**
   * Gets all users orders
   * @param userId accepts users id
   * @param isAuthenticated accepts boolean
   * @returns a list of user's orders Ids
   */
```
To demonstrate new functionality, add functionality demo file in `manuals` directory and don't modify App.js, if it's not necessary.

Don’t style by tags or ID, use classes. When you write CSS remember about right order: 

1. Positioning: 
  I - position,
  II - z-index,
  III - top,
  IV - right,
  V - bottom,
  VI - left
2. Display and box model: 
  I - display,
  II - overflow,
  III - box-sizing,
  IV - width,
  V - height,
  VI - padding,
  VII - border,
  VIII - margin
3. Other: 
  I - background,
  II - color,
  III - font-family,
  IV - font-size,
  V - text-align

Push changes at least at the end of day, commit changes after you have finished some part of your task.


### Naming convention<a name="naming"></a>

Use pascal case in reusable components and class names (i.e. `MenuButton`), and camel case in method/variable names (i.e. `getAllOrders`). To import from file use import statements, i.e. `import App from './app/App'`.

### Testing<a name="tests"></a>

We are using jest as our main testing tool. For E2E testing we will use cypress. To run all tests run script from IDE or type `npm test` in console. To run tests from single file call `npm test test/<filename>`. Also you can check coverage of our code by typing `npm run test:cov`. Do not test plain objects, get/set methods and methods with unpredictable results (random/current time). Name file with tests like `<filename of tested class>.spec.ts` i.e. `calculator.spec.ts`. Run tests to your method every time you change something in it, and once you have done, run all tests to ensure, that everything works well.


### Pull Requests<a name="pr"></a>

Don’t commit to develop or main branches. Create an individual branch for every bug/feature. Follow that naming convention:
> `<type of issue>/#<number of issue>-<name referring to issue title>`

Create branch from up-to-date develop branch. Before creating pull request merge your branch with develop and resolve eventual conflicts. Remember to format your code with format script (`npm run format`) and push changes to origin. In every PR there should be at least one reviewer, a Techlead or someone indicated by him. In pull request description write closes #<number of issue>. 

### Comments<a name="comments"></a>

Write `// FIX:` and `// TODO:` with short description, if you have to wait for other part to be finished or you have to solve some problems, it will help to understand problem and allow other member of team to help you solve it. Try to write your code clearly, so there will be no need of more comments (unless you have to name variable or method with 100 character name). 

## Additional information and links<a name="bonus"></a>

### Stack<a name="stack"></a>

* SCSS
* BEM
* HTML
* Jest
* Cypress
* React
* Node
* Express
* MongoDB
* Mongoose

### Helpful links<a name="links"></a>

BEM: http://getbem.com/
