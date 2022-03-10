# Prerequisites
* [PlanetScale CLI](https://github.com/planetscale/cli)
  * PlanetScale DB Access (Contact Sly Puffin)
  * [PlanetScale Login](https://docs.planetscale.com/tutorials/connect-any-application)
  * .env file for PlanetScale (Contact Sly Puffin)
# Running Locally
## Connect to the DB
1. Install the PlanetScale CLI (see Prerequisites above).
2. Log into PlanetScale via a browser.
3. Authenticate PlanetScale in the CLI (see "PlanetScale DB Access" above).
4. Confirm the .env file is set up and in the root directory of gyrifier-app.  
  4a. If you have multiple organizations using PlanetScale, see an available list and select by running:  
  `pscale org switch`
5. Run the following command in the command line of choice (Note: Two commands will be run at the same time. It is recommended that you use the same command line software for both commands).  
`pscale connect <table name> <table branch> --port 3309`  
6. After successful connection, run the application:  
`npm run dev`


# VSCode
## Recommended Extensions
* [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
* [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
* [Babel JavaScript](https://marketplace.visualstudio.com/items?itemName=mgmcdermott.vscode-language-babel)
* [Prisma](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma)
## Tailwind IntelliSense
In the project directory, include the following folder and files within:  
.vscode  
.vscode/css_custom_data.json  
.vscode/settings.json
### settings.json
`{
  "css.customData": [".vscode/css_custom_data.json"]
}
`
### css_custom_data.json
`
{
  "version": 1.1,
  "atDirectives": [
    {
      "name": "@tailwind",
      "description": "Use the `@tailwind` directive to insert Tailwind's `base`, `components`, `utilities` and `screens` styles into your CSS.",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#tailwind"
        }
      ]
    },
    {
      "name": "@responsive",
      "description": "You can generate responsive variants of your own classes by wrapping their definitions in the `@responsive` directive:\n```css\n@responsive {\n  .alert {\n    background-color: #E53E3E;\n  }\n}\n```\n",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#responsive"
        }
      ]
    },
    {
      "name": "@screen",
      "description": "The `@screen` directive allows you to create media queries that reference your breakpoints by **name** instead of duplicating their values in your own CSS:\n```css\n@screen sm {\n  /* ... */\n}\n```\n…gets transformed into this:\n```css\n@media (min-width: 640px) {\n  /* ... */\n}\n```\n",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#screen"
        }
      ]
    },
    {
      "name": "@variants",
      "description": "Generate `hover`, `focus`, `active` and other **variants** of your own utilities by wrapping their definitions in the `@variants` directive:\n```css\n@variants hover, focus {\n   .btn-brand {\n    background-color: #3182CE;\n  }\n}\n```\n",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#variants"
        }
      ]
    },
    {
      "name": "@apply",
      "description": "Use @apply to inline any existing utility classes into your own custom CSS.",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#apply"
        }
      ]
    }
  ]
}
`