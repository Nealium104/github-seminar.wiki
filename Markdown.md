# What is this?
Markdown is technically speaking a markup language similar to HTML where there are essentially some extra characters that will be used to convey the structure of the document. I’ll be going through some of the basics here.

# Headings
Headings are communicated through the number of “#” characters before the title. E.g., “# Heading 1” You can nest these to differentiate your content. Most of the time, the thing interpreting your markdown will make the headings progressively smaller, and in some cases, they’ll even change the colors to make it easier to differentiate between headings.
```markdown
# This is the syntax for making a top level heading
This is the most important content.

## And this is the syntax for a second level heading.
The headings can get down to 6 levels deep.

###### This is a sixth level heading
```
# Linking
In many wikis, you can link to other resources. There is usually a different system for linking internally and externally.

## Linking Internally
In many wikis that use markdown, you can do internal linking, for example the homepage of this wiki is [[github]], and you can view the page on [[issues]] if you click that link.

## Linking Externally
You can also link to external resources, for example if you have a question, you can search [google](https://google.com) for an answer.

# Text Decoration
You can also decorate your text like many rich text editors by wrapping your content in certain characters. This tends to be one of the most variable parts of using markdown, but the following is a guide for GitHub specifically:
* **For bold**, just wrap your phrase/word in double asterisks `**like this**`
* _For italics_, wrap your phrase/word in single underlines `_like this_`

# Making Lists
Lists have a couple options. First, you can start a line with hyphens, or you can start a line with asterisks. In either case you will get the same result.

`- Do thing`
- Do other thing
- Do third thing

`* Do thing`
* Do other thing
* Do third thing

## Making Checklists
In addition, you can make checklists by appending a [ ] to your list item. And you can check the box through the UI once it’s been rendered, or you can check it by writing [x] instead of an empty box. Important to note, you need _something_ to be in the box. Whether it’s checked with an x or left open is up to the user.
- [x] Make a box
* [ ] But don’t check the second one (you can’t check it unless you have write privileges)