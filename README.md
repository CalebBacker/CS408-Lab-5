# web-dev-starter

This is a starter project for web development with no frameworks and minimal
dependencies. It is intended to be a starting point for web development projects
that are written in plain HTML, CSS, and JavaScript.

## Getting Started

To get started, clone this repository and run the following commands:

```bash
npm install
```
This will install the necessary dependencies for the project.

## Development

It is recommended to use the VSCode Live Server extension to run the project
locally. This will allow you to see changes in real-time as you make them. There
is no need to run a build process or refresh the page manually. Additionally,
you do not need to setup a local server to run the project.

## Testing

To run the tests for the project, run the following command:

```bash
npm test
```

## Accessibility Lab Answers

All lab 5 files are in the accessibility-lab folder.

Launch the web page by using live preview in VS code, or by hitting run in IntelliJ.

Colors:
The main background fails WCAG AA and WCAG AAA for normal text and for large text. 
The contrast ratio is 2.79:1, which is below the minimum requirement of 4.5:1 
for normal text and 7:1 for AAA compliance. 
The background color should be brighter for clearer contrast.
changed background color to white.

you have to navigate it using tab, the arrow keys don work for anything other 
than scrubbing through the videos.

I changed the navigation part of the menu wrapped in div to simply a nav element.
I added alt text to the images to help screen readers.

Added video transcription as well as a download option.

hid the search label with css so that it is still accessible to screen readers.

made the show/hide comment button wrk with tab and return to open and close the comment section.

Updated the table to have a better summery description, as well as adding solid lines to separate 
the rows and columns.

The first other thing I would add for accessibility is a skip to main content link like we saw with the BSU page.
The second would be testing and optimizing the website for mobile users as well as desktop.