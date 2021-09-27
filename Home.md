# About the website
Website : https://tdv-site.netlify.app/

Schema : https://drive.google.com/file/d/1vWjag9J_ZMAuAItaFjivXn6j2TTKLbv4/view

# Developer resources 

- [Gatsby basics](https://www.gatsbyjs.com/docs/)

## User documention usefull for developers
See notion for step by step documention for common action : add a user, add a sponspor, add pictures ...
It's a good way to get an overview of the data and content folders usage.

## Data source 
   -  [Sourcing](https://www.gatsbyjs.com/docs/how-to/sourcing-data/)
        - Using CSV file for sake of simplicity  eg. `src/data/membres.csv` 
        - Querying from Notion
   - [Querying](https://www.gatsbyjs.com/docs/how-to/querying-data/)
        - GraphQL
        - hooks -> are used to render React components (views) based on data

## Node processing 
   - [Plugins](https://www.gatsbyjs.com/docs/how-to/plugins-and-themes/) : plugins are mainly used for pages creation, see [current custom plugins](https://github.com/ToulouseDataViz/website#data-sourcing--custom-plugins)

## Adding pages
- Create page by adding them to ` src/pages` 
   - [Markdown mdx](https://www.gatsbyjs.com/docs/glossary/mdx/)  pages,  eg. ` test.mdx` 
   - Javascript page, eg. ` index404.js` -> not recommended
   - mdx+ React component, eg. ` association.mdx` 
   - mdx+ React component+data source (see below), eg.  ` offres.mdx` 

- Generate page with CreatePages (to be done in custom plugins)
   - See [current custom plugins](https://github.com/ToulouseDataViz/website#data-sourcing--custom-plugins)
   - [Simple](https://www.gatsbyjs.com/docs/how-to/querying-data/using-gatsby-without-graphql/) -> not recommended
   - Create a plugin that fetch a source and build pages from template (`src/templates`)

#  React component 
   - Example:  `src/components/Button.js` 
   - [Styling](https://www.gatsbyjs.com/docs/how-to/styling/)
        - dual approach SCSS (them legacy) + punctual MUI component local style (could be rethink)

