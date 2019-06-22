# Welcome to the User-Registration-Form-Using-jQuery-and-Bootstrap
# Building A User Input Form Using Bootstrap and jQuery
**QUICK SUMMARY**

The speed of development is one of its major advantages. If you want to develop an application or a website promptly, it is imperative to consider using Bootstrap. It helps to save your coding effort by offering less CSS functionality and pre-built blocks of code rather than structuring code from the scratch.This article aims to help you avoid mistakes and assist you with building your own User Input Form.
> Why Bootstrap ?
- Bootstrap is the most popular framework for creating layouts. 
- Bootstrap's responsive CSS adjusts to phones, tablets, and desktops.
- Mobile-first styles are part of the framework.
- Bootstrap is compatible with all modern browsers (Chrome, Firefox, Internet Explorer, Safari, and Opera).

> What is jQuey ?

jQuery is a lightweight, "write less, do more", JavaScript library.The purpose of jQuery is to make it much easier to use JavaScript on your website.jQuery takes a lot of common tasks that require many lines of JavaScript code to accomplish, and wraps them into methods that you can call with a single line of code.jQuery also simplifies a lot of the complicated things from JavaScript, like AJAX calls and DOM manipulation.
The jQuery library contains the following features

HTML/DOM manipulation
CSS manipulation
HTML event methods
Effects and animations
AJAX
Utilities

* Tip: In addition, jQuery has plugins for almost any task out there.

## IF YOU SEARCH FOR HOW TO CREATE USER INPUT FORM USING jQuery AND BOOTSTRAP,YOU WILL come across many different approaches and libraries.HTML,CSS-in-JS libraries,Validation using Bootstrap Validators.You come across all of these in articles and blogs, tutorials.

 How do we choose between them? Why do so many approaches exist in the first place? If you’re already comfortable with one method, why even consider moving to another?

In this article, I’m going to take a look at the code I have used for creating registration form using Bootstrap and validating it using jQuery. I’ve worked on, comparing features from what I’ve actually encountered rather than summarizing the content.We will have a look at bootstrap forms also have a look at not just how we style forms in a beautiful way like this but also how we validate them and make sure that we provide good user feedback to ensure our users can really work with our forms in the way we want them to work with.

> Getting Started

This tutorial was created from a programmer’s perspective and If you have atleast some basic knowledge of HTML and CSS,It should help you get started with creating, organizing and maintaining a user registration form.

> Requirements

Before starting, there are some requirements that we have to cover to define the code using Bootstrap and validating it.

> Creating Registration form using Bootstrap

Now we're going to create a Bootstrap template of User Registration Form by including the HTML,Bootstrap CSS and JS files, as well as other JavaScript dependencies like jQuery.

> How do we add forms ?

It's actually pretty straight forward first of all we add the form element not strictly required for bootstrap but semantically it makes sense to create a HTML form I guess and in there a typical form obviously has some inputs.let's say we add an input element type text and we could give that some name like maybe user name whatever you want to fetch eventually with that input and we could have another input maybe off type password and we could well fetch the user password so this would be like a typical standard form.

### Create a basic HTML form and add CSS and Bootstrap links to it
![HTML 5](https://www.oxfordwebstudio.com/user/pages/06.da-li-znate/sta-je-html/sta-je-html.jpg)

Now we probably also want to have some labels to give the user an idea of what we actually want to get so we could add a label here for an element with the ID user name, so let's add that ID here too and this is not required by bootstrap this just semantically makes sense here and let's add another label in front of the password for an element with the ID password so let's add this ID here.
Also add ID first name and last name along and keep it optional.Further add a checkbox of Terms and Conditions page and make it mandatory.

****Tip:Create div’s of class “form-group” for every different ID’s.