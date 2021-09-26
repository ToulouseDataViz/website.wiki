# About the website
See the website : https://tdv-site.netlify.app/
Schema : https://drive.google.com/file/d/1vWjag9J_ZMAuAItaFjivXn6j2TTKLbv4/view

# Developer resources 

- [Gatsby basics](https://www.gatsbyjs.com/docs/)

## Adding pages
- Create page by adding them to ` src/pages` 
   - [Markdown mdx](https://www.gatsbyjs.com/docs/glossary/mdx/)  pages,  eg. ` test.mdx` 
   - js pages, eg. ` index404.js` 
   - mdx+ React component, eg. ` association.mdx` 
   - mdx+ React component+data source (see below), eg.  ` offres.mdx` 

- Generate page with CreatePages
   - [Simple](https://www.gatsbyjs.com/docs/how-to/querying-data/using-gatsby-without-graphql/)  
   - From template
   
## Data source 
   -  [Sourcing](https://www.gatsbyjs.com/docs/how-to/sourcing-data/)
        - Using CSV file for sake of simplicity  eg. `src/data/membres.csv` 
        - Querying from Notion
   - [Querying](https://www.gatsbyjs.com/docs/how-to/querying-data/)
        - GraphQL
        - hooks
        - views (React component)

## Node processing 
   - [Plugins](https://www.gatsbyjs.com/docs/how-to/plugins-and-themes/)

#  React component 
    - Example:  `src/components/Button.js` 
    - [Styling](https://www.gatsbyjs.com/docs/how-to/styling/)
        - dual approach SCSS + punctual MUI component local style (could be rethink)

