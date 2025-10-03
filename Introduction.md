## Welcome to the HtmlPuzzles wiki! 

First, it is important to understand that this project was created solely for the purpose of studying HTML rendering. This means that this project is not suitable for commercial projects where stability is important, and there are no tests in the project.

**_If everything I have said does not scare you or put you off, then welcome!_**

## Idea

Some time ago, I watched a year-old video by streamer Tscoding, where he explained how React works under the hood. He showed enough for me to feel that it could be done better. I understand my capabilities and, more importantly, my limitations, so I decided to try to implement a library for server-side HTML rendering. But one of the important questions was, “How will my library differ from others?” I understand that I won't be able to come up with something revolutionary, but at the same time, I wanted it to have its own unique features.

After analyzing libraries for this purpose, I realized that they use the template package and ugly {{}} for marking expressions. I found this very inconvenient and unattractive, so I decided to create a library that would allow me not only to write my logic inside HTML, but also to describe it in code and transfer it to my own custom HTML tags.