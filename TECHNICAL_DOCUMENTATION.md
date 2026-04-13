# Tech Deep Dive: React
**Written by:** Abhishek Dige(LCB2025006)

---

## The Hook: Why I Chose This Stack
# React makes frontend look like playing with LEGOS and No Reaload!
React's component based architecture lets you easily build components and swtich them for eg. you could create a Navbar component and use it on every page. Any change you make in navbar component is visible in all pages. Because of virtual dom , it automatically does comparisons with actual dom and changes only whats required so no reload when you click on a link!.


## Under the Hood: How it Works
React is a library(somebody else has written code which we can use-thank this person). You can initialise react project with the help of vite or CRA(Create-React-App), it lets you customise your project. As i said above react has component based architecture , heres actually how you do it-

React apps are made out of components. A component is a piece of the UI (user interface) that has its own logic and appearance. A component can be as small as a button, or as large as an entire page.

React components are JavaScript functions that return markup:
```
function MyButton() {
  return (
    <button>I'm a button</button>
  );
}
```
Now that you’ve declared MyButton, you can nest it into another component:
```
export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton />
    </div>
  );
}
```
React has many features and to use those features we need ... `REACT HOOKS`.

Hooks let you use different React features from your components. You can either use the built-in Hooks or combine them to build your own.There are many types of hooks - State hooks, context hooks, ref hooks. I would advise to explore them on your own it would be more fun.

Other important concept is react-routing. Very useful in navigation. You have to install react-router-dom module to use it. Heres a basic example -
```
import ReactDOM from "react-dom/client";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./pages/Layout";
import Home from "./pages/Home";
import Blogs from "./pages/Blogs";
import Contact from "./pages/Contact";
import NoPage from "./pages/NoPage";

export default function App() {
return (
<BrowserRouter>
<Routes>
<Route path="/" element={<Layout />}>
<Route index element={<Home />} />
<Route path="blogs" element={<Blogs />} />
<Route path="contact" element={<Contact />} />
<Route path="*" element={<NoPage />} />
</Route>
</Routes>
</BrowserRouter>
);
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```
You can show any page based on url path without any reload(yes,no reload!).


## The Trade-offs: Pros and Cons
i told you the pros above . it is also good because its very flexible it doesnt care what else you use . you can use other libraries with it , other hooks (like web3 hooks from wagmi), you can use any other framework for backend. Cons ... personally , i think there arent any maybe there is  learning curve to this. That is the one con i found on internet 
``React.js, while a powerful and widely-used library for building interactive user interfaces, has certain limitations when it comes to SEO (Search Engine Optimization). These challenges primarily stem from its reliance on client-side rendering (CSR), which can impact how search engines index content.``

## From Theory to Practice: Overcoming Roadblocks
As i talked above, React has kind of steep learning curve.I would advise you to practice it daily instead of cramping it in 12 hour oneshot. this is something you will master with practice. Build projects, write code, debug. Thats how you should react to React : ).

