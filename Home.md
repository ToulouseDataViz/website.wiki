# About the website
See the website : https://tdv-site.netlify.app/
Schema : https://drive.google.com/file/d/1vWjag9J_ZMAuAItaFjivXn6j2TTKLbv4/view

# Developer resources 

- [Gatsby basics](https://www.gatsbyjs.com/docs/)

## Adding pages
- Create pages by adding them to ` src/pages` 
   - [Markdown mdx](https://www.gatsbyjs.com/docs/glossary/mdx/)  pages,  eg. ` test.mdx` 
   - js pages, eg. ` index404.js` 
   - mdx+ React component, eg. ` association.mdx` 
   - mdx+ React component+data source (see below), eg.  ` offres.mdx` 

- Generated pages with CreatePages
   - [Simple](https://www.gatsbyjs.com/docs/how-to/querying-data/using-gatsby-without-graphql/)  
   - From template
   
## Data source 
   -  Fetch
        - Using CSV file for sake of simplicity
        - Querying from Notion
   - Consuming
        - GraphQL
        - hooks
        - views (React components)

## Node processing 
   - plugins

#  Components overview
    - Example  `src/components/Button.js` 
    - Styling
        - dual approach SCSS + punctual MUI component local style (could be rethink)

