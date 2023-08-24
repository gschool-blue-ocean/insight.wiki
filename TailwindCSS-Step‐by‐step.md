First step is getting it installed with Vite to work with our project

Source Docs: https://tailwindcss.com/docs/guides/vite
Tailwind CSS cheatsheet: https://tailwindcomponents.com/cheatsheet/

All TailwindCSS short-cuts correspond directly with a CSS style.

Example of tailwind config file customizations:

`/** @type {import('tailwindcss').Config} / <br></br>
export default {  <br></br>
content: ["./index.html", "./src/**/.{js,ts,jsx,tsx}"], <br></br>
theme:{ <br></br>
extend:{ <br></br>
fontFamily:{ <br></br>
ubuntu:["Ubuntu","sans-serif"], <br></br>
capras:["Caprasimo","cursive"], <br></br>
}, <br></br>
colors:{ <br></br>
customGreen:"#73b38b", <br></br>
customGray:"#acbc9c", <br></br>
customGreenStart:"rgba(196, 220, 164, 1)", <br></br>
customGreenMid:"rgba(186, 213, 164, 1)", <br></br>
customGreenEnd:"rgba(148, 203, 156, 1)", <br></br>
}, <br></br>

,} <br></br>
,plugins:[], <br></br>

};` <br></br>

You can take any tailwind shortcut example h for height and say h-[ 10rem ] and put a custom size in brackets.

Example of an inline style:

`<div className="flex items-center justify-between p-4"></div>`

All styles are declared with className, if you want to track a certain div we will have to use id’s

VS Code recommended extensions:

1.Headwind

2.Tailwind CSS IntelliSense

3.Tailwind Shades
