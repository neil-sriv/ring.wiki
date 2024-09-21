
## Frontend
All frontend files are located within the `/react` directory.
### Code Structure
#### /react
- `openapi.json`: is used to auto-generate a type-safe API client
- `modify-openapi-operationids.js`: is a script that helps clean the openapi.json file
- `/src`: contains all the `react` code to render the FE
- `client.Dockerfile`: see [[#Infrastructure]] for more information about docker
##### /src
- `/client`: Contains all the generated type-safe Models, Schemas, and Services that make up the API client. Should very rarely be edited manually.
- `/components`: Contains most react components so they can be re-used across the app if necessary. This is the most edited directory in `/react` and where most of the visual rendering logic exists + component specific code for fetching/mutating data
- `/hooks`: Hooks are a completely React specific concept (AFAIK) that allow you to inject specific logic in different places. If you want to know more, I recommend watching a video because more of React knowledge is just trial & error.
- `/routes`: page routes, the structure is due to TanStack Router usage. This is where you would go to add new pages or as the entrypoint to an existing page. This is also the second most edited directory in `/react`.
	- There are a few files with interesting filenames that include a "$", this is for dynamic routing.
- `/util`: collection of utility functions
### TanStack
TanStack is a group of libraries that provide a ton of functionality for React projects. I use TanStack Query for graphql-like fetching of data and TanStack Router for page navigation
### ChakraUI
ChakraUI is the UI framework I'm using that has many built-in components and allows for easy styling.
### How to:
#### Update the API client with new backend endpoints
- replace `react/openapi.json` with the contents from `localhost/api/v1/docs/openapi.json`
- run the following in `/react` directory
  ```
	node modify-openapi-operationids.js && yarn run generate-client
	```

## Backend
## Infrastructure
### Docker
## DevOps