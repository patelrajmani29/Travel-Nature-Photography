# Travel-Nature-Photography
Travel and Nature Photography Webpage using HTML and CSS.
# Problem 1: Creating a Scroll Button Without JavaScript

### The Problem I Faced

While working on my Travel & Nature Photography website, in the Client Testimonials section, I wanted to create a scroll button. My goal was that whenever someone clicked on this button, they would be taken directly to another particular section of the same webpage.

Initially, I created a button using the HTML <button> element. But I faced a problem because I wanted to navigate to another section without using JavaScript.

### Research & Exploration

To solve this problem, I started searching for solutions on Google and Stack Overflow. During my research, I learned that an HTML <button> element does not have a built-in navigation feature. It is mainly used to perform actions, such as submitting a form or triggering functionality. To navigate to another section of the same webpage, JavaScript or an HTML anchor element can be used.

I read different suggestions and approaches on Google and various websites. Some information was helpful, especially the suggestion I found on Stack Overflow to replace the button with an anchor <a> tag. However, some explanations were confusing, and I was not completely sure how to implement the solution correctly.

I also took help from ChatGPT to understand how I could achieve this functionality using only HTML and CSS.

### How I Solved It

I searched on ChatGPT and asked: "I want to create a button that, when clicked, will bring me to my destination. So don't give me the solution or hints. I want to learn from this problem.

ChatGPT helped me with this. Instead of directly giving me the solution, it guided me so that I could understand the concept myself.

I learned that an anchor <a> tag is the appropriate HTML element for navigating to another section of the same webpage because its href attribute supports fragment identifiers that point to elements within the current document.

I understood two important concepts:

1. Source: The place from where I want to start scrolling. This is the anchor element that the user clicks.
2. Destination: The place where I want to reach after clicking. This is the HTML element whose ID matches the fragment identifier in the anchor's href attribute.

It suggested that I needed to define the destination ID inside the href attribute. The (#) symbol indicates that the link points to an element ID within the same webpage.

I also needed to give the anchor element an ID so that I could target and style it using CSS.

For example, href="#next-section tells the browser to find the element with id="next-section and navigate to that location.

This is my source element:

<a href="#next-section" id="scroll">
    <!-- source: The element the user clicks  -->
</a>


Here:
<a> creates an anchor (link) element.
href="#next-section" specifies the destination using its ID.
id="scroll" uniquely identifies the anchor element so that I can style it using CSS.

And this is my destination element:

<section id="next-section">
    <!-- Destination: The section where I want to reach -->
</section>

Here:
<section> defines a section of the webpage.
id="next-section" gives the section a unique identifier.
The ID must match the fragment identifier used in the anchor's href attribute.

When the user clicks the anchor, the browser finds the matching destination and scrolls to it. No JavaScript is required.

To make the scrolling smooth instead of jumping instantly to the destination, I used the CSS scroll-behavior property:

css
html {
    scroll-behavior: smooth;
}

Here:
html targets the root HTML element.
scroll-behavior controls how scrolling happens when navigation moves to a different position in the document.
smooth makes the browser scroll gradually instead of moving instantly to the destination.

I also wanted to control where the destination section would appear on the screen after scrolling. So I discovered the scroll-margin-top CSS property.

I applied it to my destination section:

css
#next-section {
    scroll-margin-top: 100px;
}

Here:
#next-section targets the element with the matching ID.
scroll-margin-top defines an additional top margin around the element's scroll snap area, which is also considered during fragment navigation.
100px creates an additional 100px of space above the destination when the browser scrolls to it.

For example:
10px - A small amount of additional space above the destination.
100px - More additional space above the destination.
200px - Even more additional space above the destination.

This helped me understand how to control the final scroll position according to my layout requirements.

### What I Learned from This Problem

How the href attribute connects a source element to a destination using a matching ID.
How fragment navigation works within the same webpage.
Why an anchor (<a>) element is more appropriate than a <button> for navigation.
How to implement smooth scrolling using the CSS scroll-behavior property without JavaScript.
How the scroll-margin-top property controls the additional spacing around a destination during scrolling.
I use AI as assistants instead of dragging and dropping code without understanding how things work.

### My Learning Experience

This problem helped me learn a new concept in HTML and CSS. Initially, I was confused about how to navigate from one section to another without JavaScript. But after researching, exploring different approaches, and understanding the source and destination concepts, I was able to solve the problem myself.
