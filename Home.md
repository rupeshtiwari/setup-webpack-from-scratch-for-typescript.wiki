Setting up Webpack for any Typescript project from Scratch
Welcome to the hands-on guide to setup webpack in your upcoming typescript project. Please follow the steps and you should be able to create your own webpack project.

Steps to Setup Webpack in Typescript Project
Create a Typescript node.js project.
Install Dependencies with webpack & typescripts.
Use Webpack CLI to crate webpack.config.js file and modify webpack.config.js based on our need.
Add Build script in package.json At this point you should see the dist folder created with bundle file.
Create TypeDefinition Bundle.
Creating a Typescript Node.js Project
Run below script to create default node.js project.

npm init --y
Step 1- Install Dependencies
Run below script to get all of the dependencies

npm i -D wepack-cli webpack typescript ts-loader declaration-bundler-webpack-plugin copy-webpack-plugin clean-webpack-plugin @types/node @types/webpack
package.json looks like this:

{
    "name": "@scci-questions/itemslibrary-contracts-app",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {},
    "keywords": [],
    "author": "",
    "license": "ISC",
    "devDependencies": {
        "@types/node": "^12.0.4",
        "@types/webpack": "^4.4.32",
        "clean-webpack-plugin": "^3.0.0",
        "copy-webpack-plugin": "^5.0.3",
        "declaration-bundler-webpack-plugin": "^1.0.3",
        "ts-loader": "^6.0.1",
        "typescript": "^3.5.1",
        "webpack": "^4.32.2",
        "webpack-cli": "^3.3.2",
        "wepack-cli": "0.0.1-security"
    }
}
Step 2- Add TSConfig File ( required for typescript project)
Add tsconfig file at the root of the project tsconfig.json

{
  "compilerOptions": {
    "module": "commonjs",
    "noImplicitAny": true,
    "removeComments": true,
    "preserveConstEnums": true,
    "sourceMap": true,
    "declaration": true,
    "moduleResolution": "node",
    "outDir": "./dist",
    "rootDir": "."
  },
  "include": ["src"]
}
Step 3- Create Calculator.ts file
src\calculator.ts

export class Calculator {
    static version = '1'
    constructor() {}
    add(a: number, b: number) {
        console.log(`version ${Calculator.version}`)
        return a + b
    }
}
Step 4- Create Index.ts File
create index file to export all of the public apis/modules.

src\index.ts

export * from './calculator'
Creating Webpack.config.js file
Run below script to go with interactive webpack cli

npx webpack-cli init
Webpack cli will ask you below questions and then it will create the webpack.config.js file automatically See my answers to below questions.

? Will your application have multiple bundles? No
? Which module will be the first to enter the application? [default: ./src/index]
? Which folder will your generated bundles be in? [default: dist]:
? Will you be using ES2015? No
? Will you use one of the below CSS solutions? No
questions

Will you be using ES2015?

Answer: No, since I will use Typescript therefore I answer No to below question.

Will you use one of the below CSS solutions?

Answer: No, since My project is purely typescript library project I don't have web project also I don't have html css. Therefore, I selected no for CSS question.

Adding Entry Point in Webpack
    entry: {
        "mylib": path.resolve(__dirname, 'src/index.ts')
    },
Adding Typescript Loader
Add below rule in your webpack.config.js file.

  module: {
        rules: [
            {
                test: /\.ts$/,
                exclude: [/node_modules/],
                loader: 'ts-loader'
            }
        ]
    },
Remove Chunk Hashing
Normally webpack will create a bundle file with hashed file name. I personally don't like it therefore I am removing the hash from output. Feel free to skip this step.

webpack.config.js

    output: {
        chunkFilename: '[name].js',
        filename: '[name].js'
    },
Add devtools
In webpack.config.js add devtool

devtool:'source-map',
Add Resolve for Typescript extensions
In webpack.config.js add resolve

resolve: { extensions: ['.ts'] },
Add Build Script in package.json
"scripts": {
    "build": "webpack"
},
Now if you run npm run build you should see the dist folder to be created with your output file.

Build Output in Dist Folder:

Build Output in Dist Folder

Create TypeDefinition Bundle
It is always a good idea to also create type definition bundle so that your library can be used by other projects and they can get the type intellisense.
