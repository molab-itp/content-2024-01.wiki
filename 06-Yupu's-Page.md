## In-class questions:

1. I used several programming languages, including Python, C++, C#, and JavaScript. Currently, I mainly use C++, C#, and JavaScrip for classes and projects.
2. My favorite mobile app is Apple Wallet. It is just so elegant. Its interface, animation, and interaction are intuitive, good-looking, and most importantly do not undermine its functions.
3. I do not currently have a concept for final project.

## Week 1

I watched Day 1 - 10 of 14-day Swift tutorials. I also went through the comparisons between Swift and other languages including JavaScript and C++.

Total hours of learning: 7-8 hours

## Week 2

1. Finishing watching 14 days in 100 Days of Tutorials. Now I think I have a relatively fair grasp of the basics of Swift, but definitely need more practice in terms of using the codes and reading others' examples. One thing I am still not clear is to unwrap optional types and error handling.

2. Started looking at some examples of SwiftUI. I will start learning basics of Swift UI from next week

## Week 3

1. Started SwiftUI tutorials in the 100 Days of Swift. I find the project-based learning very helpful and interesting. It not only shows me how I should approach Swift from a technical aspect, but also the anatomy of iOS apps and artistic designs. I finished the first projects and started the second one.

2. For the final project, I have the idea to redesign and develop an AR app that I did with Unity before. Here's the link to the project: https://github.com/Yupu-Chen/AugGalleryFinal

## Week 5

1. I have started experimenting with the technical part of my final project as I plan to use ARKit (accidentally I find out a new library called RealityKit). However, I have some problems reading Apple's documentations. Even though there are alternative documentations and tutorials, Apple's is one of the most concise ones. [Documentation I am talking about](https://developer.apple.com/documentation/arkit/arkit_in_ios/environmental_analysis/placing_objects_and_handling_3d_interaction)

## Week 6
1. Continued with 100 Days of SWIFTUI and currently on Project 6.
2. Experimented with JSON encoding and decoding with Userdefaults. Applied this feature to the countdown app made in the previous week
3. Continued to read documentations and samples for RealityKit and ARKit

Total hours of learning: 5~7 hours

## Week 7
For this week's assignment, I decided to further explore RealityKit and images because these are the two essential features of my final project. I was able to use PhotosPicker to access the user's photo album, but the AR function does not work very well. The AR scene is working and the 3D object can be placed, but the object's material is not updated with the user's selection of image as expected. Here are some resources I have referred to
1. https://developer.apple.com/documentation/arkit/arkit_in_ios/environmental_analysis/placing_objects_and_handling_3d_interaction
2. https://maxxfrazer.medium.com/realitykit-component-entity-bc59acb60728
3. https://stackoverflow.com/questions/65461516/how-do-i-trigger-updateuiview-of-a-uiviewrepresentable

I also tried to use ChatGPT to spot any issue, but it failed to do so.

## Week 8
This week, I looked into threads and DispatchQueue to better understand the update of UIs and background processing. I also studies the ARstarterscene, which helps me better understand how RealityKit works and interactions among anchors, entities, and scenes. Based on these understanding, I updated the previous AR app. The AR function so far works very well and user is able to place photos in their phone album to the environment in the form of boxex. However, I tried to create a photo selection view where some works of art are stored. This is not working. Details and resources I used are in the README file of the project folder.

## Week 9
For this week, I spent half of the time looking into Firebase and multi-user experiences. I created my own Firebase project and built the FireCard with my own datebase. For the rest of the work, I kept working on my final project. I combined UI elements with the AR function and it works well right now. My plan for the next week is to develop the image selection function so that users can put the selected artwork to their virtual environment using Combine and models.

## Week 10
Final Project Proposal

For the final projet, I plan to develop an AR app that allows users to put famous works of art to their own environment, creating a curation experience for users as if they are the curators in museums. The inspiration of this project comes from a project at a Dutch museum called DIY Archive, in which people were asked to pull up their favorite pieces from the collections and hang them onto the wall along with others' selections. They were free to take down others' choices or change positions. This shows the participatory feature of modern museums and exhbitions. It also explores the roles of museums as places of education, communication, and collaboration rather than just one-sided monologue.

So far, I've finished the basic AR setups and functions as well as some of the UI designs. I will later add the function that enables users to further choose and edit the positions and sizes of their selected works in the AR environment as well as community sharing functions.

Suggestions (from slayest Anya):
1. Set an anchor point on the screen to inform the user of the approximate position of the image to be placed.
2. Enable the user to delete images.
3. Allow the user to toggle the display of name.

## Week 11
Significant progress on the final project:

1. The user now can choose pictures to hang onto their walls using AR technology.
2. I modified the data model to make a better organization of the codes
3. Tried to use raycast to locate the precise place in the world to put their work of art of their choice.

## Week 13 Final Project
Link to the repository of my final project, GalleryEverywhere, https://github.com/Yupu-Chen/molab-2024-01-Yupu/tree/main/Week10%20Final