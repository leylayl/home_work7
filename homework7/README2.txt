📝 Homework 2: Reflection
What color scheme did you choose and why?
I chose a Vintage Romantic color scheme. I used a light red/blush (#F9E6E6) for the background and a deep wine red (#8b0000) for the headings and buttons. I chose this because it perfectly matches Lana Del Rey’s aesthetic—it feels nostalgic and cinematic, which fits her "Vintage Americana" musical style.

What's the difference between margin and padding?
In my own words, padding is the space inside an element, between the content and its border (like the cushion inside a shoe). Margin is the space outside the element, creating distance between it and other things on the page (like the space between two different pairs of shoes in a closet).
+1

What was the hardest part of CSS?
The hardest part was getting the images to display and center correctly. I learned that because images are "inline" by default, I had to change them to display: block in the CSS before margin: auto would work to center them. It was also tricky finding image links that wouldn't break or get blocked by "hotlinking" protection.

Show one example of a CSS selector you're proud of:
I'm proud of my hover effect for the album art because it makes the page feel interactive:

CSS
.album-art:hover {
    transform: scale(1.05) rotate(2deg);
    box-shadow: 0 12px 24px rgba(0,0,0,0.3);
}
I like how it combines a slight zoom with a tiny rotation, making the album covers look like physical photos being picked up.