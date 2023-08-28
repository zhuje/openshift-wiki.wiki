# Tutorials 
1. [Code Academy: React-101](https://www.codecademy.com/learn/react-101)
[https://www.codecademy.com/learn/learn-advanced-react](https://www.codecademy.com/learn/learn-advanced-react)
2. [Typescript + React CheatSheet: A Best Practices Guide for Using Typescript and React](https://github.com/typescript-cheatsheets/react#reacttypescript-cheatsheets) 

# React Functional Components vs Plain Typescript 
<img width="742" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/832b1dc1-8202-4a2e-a621-77626ed2833a">
[https://stackoverflow.com/questions/59988667/typescript-react-fcprops-confusion](https://stackoverflow.com/questions/59988667/typescript-react-fcprops-confusion)

> "It provides typechecking and autocomplete for static properties like displayName, propTypes, and defaultProps - However, there are currently known issues using defaultProps with React.FunctionComponent. See this [issue](https://github.com/typescript-cheatsheets/react#you-may-not-need-defaultprops) for details - scroll down to our defaultProps section for typing recommendations there."

# Context and Providers 
Source : [https://www.freecodecamp.org/news/context-api-in-react/](https://www.freecodecamp.org/news/context-api-in-react/)
- Providers create a store. 
- Context is how access the store. 
- This avoids 'prop drilling'. Prop drilling means passing your props down through several layers before it reaches the right component. This adds unnecessary bulk to your code and can confuse if the prop is doing nothing but being passed down to a child component. 
- BEFORE : Image show prop drilling <br/>
![image](https://github.com/zhuje/openshift-wiki/assets/59589720/c1fc0da2-74b1-4d00-9ceb-417f3721fd2b)
- AFTER:  Image shows Context API usage <br/>
![image](https://github.com/zhuje/openshift-wiki/assets/59589720/a6e963be-d39a-42c2-bf01-1ada5aae07a4)



