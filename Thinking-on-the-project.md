
# Goal of this project

* For the overall initiative
   * Test the concept (especially the 1 month deadline)
   * Specify clearly the initiative as I'm going
   * Start to create everything related to the overall project => color and style theme etc..
* This project
   * Create a portfolio
   * Can be access easily / share easily
   * Beautiful / performant
   * Easy to update when new project will be added (no hard code of the content)
   * With a technology that I never tried (no ReactJS, Angular)

# Technically

## First thoughts

### Types of architecture

#### 3 tier web application
Presentation / Application / Data tier

Front-end / Back-end / DB

Classic integration, would work but too classy

[[https://mobidev.biz/wp-content/uploads/2021/07/3-tier-web-architecture.jpg | width=500px]]


#### Server Side Rendering (SSR)
=> content is rended in the server side along-side the back-end

Not a fan, seems a little bit old school

[[https://mobidev.biz/wp-content/uploads/2021/07/ssr-web-app-architecture-diagram-1.jpg| width=500px]]

#### SSG Static Site Generation
Could be nice, need to check if adding new content would be easy

Really fast 

some stacks : Jekyll and Hugo, Gatsby, VuePress


[[https://mobidev.biz/wp-content/uploads/2021/07/ssg-web-app-architecture-diagram-1-scaled.jpg| width=500px]]

#### Single page application
Could be nice but already done one

[[https://mobidev.biz/wp-content/uploads/2021/07/spa-web-app-architecture-diagram.jpg| width=500px]]

#### PWA
Seems not cool as it used to, the goal is not to use any native feature so not usefull

[[https://mobidev.biz/wp-content/uploads/2021/07/progressive-web-app-architecture-diagram.jpg| width=500px]]

#### ISOMORPHIC
Architecture seems really promising => really fast, nice UI/UX

The stack has to be javascript 

#### Hosting etc
Will go for AWS cause why not and I need to create a full architecture with it

[[https://mobidev.biz/wp-content/uploads/2021/07/aws-web-app-architecture-diagram.jpg| width=500px]]

### Now what do we keep?
* Full AWS hosting
* More infos on ismorphic and SSG

#### SSG also called jamstack
Main idea => code something, pre-generated it and then served by a CDN
[stacks that works with SSG](https://jamstack.org/generators/)

Could definitely work with AWS see [here](https://medium.com/hackernoon/building-jamstack-applications-with-gatsby-and-aws-amplify-framework-d7e2b9e7117e) would work for authentification, add thinks in DB etc..


### Can't choose for the front-end

Will start by the back-end, because: 
* The need for the back-end is well defined
* I already know for what tech I'm going for with the back-end
* Because I like to start by the back-end!

# Sources
[Architecture in web dev](https://mobidev.biz/blog/web-application-architecture-types)   
[JamStack](https://jamstack.org)
[Isometric vs Jamstack](https://www.netlify.com/blog/2017/06/06/jamstack-vs-isomorphic-server-side-rendering/)