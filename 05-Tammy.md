# Week 1:-
Spent almost all my time studying Swift fundamentals. I have come to realize that the basics are pretty much like java. It does get confusing in between, but I think I am getting a hold of it.

# Week 2:-
In Class:
1. p5.js to develop generative art. 4 - 5 months
2. Favourite mobile app: 3D Scanner App. Get to experiment and play with a 3D environment. The interface is very easy and fun to use as well.
3. Not sure, but maybe an app that is designed and made for antisocial people, that helps them survive parties and events. 

Homework:
1. I am still working on swift fundamentals, practicing and getting used to the syntax. 
2. I did understand and had fun creating the ascii art playground, but I think I am littel lost and confused about the image playground. Can we go over that in class once again please.

# Week 3:-
In Class
1. UIGraphicsImageRender: Method to compose image together.
2. CGRect: Places where we have to describe rectangle for Swift UI
3. From UI image you can also access the symbols: SF Symbols from App Store

4. CLOSURES:
- Closure is the body of a function in between {} 
- It hs $0: called a trailing closure. it can replace "x in" and then "return x = ..."

5. OPTIONALS:
- Swift way of dealing with nil

Homework:
1. Started working on my first App.
2. I watched the WWDC intro to swift video to understand Swift UI better.
3. For the homwork app, I continued on the 10 line print tutorial to generate random images of the saem pattern when you click a button.

# Week 4:-
In Class:
1. Geometry Reader - Its a closure that gets exposed to one parameter. You can get width and height of surface

Homework:
1. For thsi week, I am continuing to work on the music app that i made last week. Since I am not feeling well, I couldnt work on a lot of things, but I tried to make the UI better.


# Week 5:-
In Class:
1. Song managemnt goes into observable object to change the song. 
2. Adapt the code to use audioDJ, that can help navigate between songs
3. To access camera, in build -> info. Go to very last and then click + -> then choose privacy microphone, bluetooth, camera -> put a descriptive tag.
4. JSON -
- There is an outer part with different categories.
- in each category is an array of names of Items
- To use:
First make a .swift file and work on it
Then make another file that would serves as a bundle decoder

# Week 6:
In Class:
1. To make the coded view easy to read: Introduce a variable called and add someView to it and put the code for that in there. Then add that view to the main content code
2. If it has a dependancy on anothjer variable, then pass the data using a function. Example func timeBarView (geo : GeometryProxy) -> some View

# Week 7:
In Class:
1. Started working on my final project. 
2. Apple 3D Capture Code - https://developer.apple.com/videos/play/wwdc2021/10076/
3. To get rif of a .git file in a folder: Command + Shift + >
4. Combine Framework - 

# Week 8:
In Class:
1. Tab View to have icons at the bottom so that when scrolling, nothing moves.
2. To open the preview: Command + option + enter
3. Debugger: 
- Click on the line where you want to debug, run on simulator. 
- Then the simulator will run untill this poiint is hit. 
- Then at the bottom, click "step Into" 
4. Window - Devices& Simulator - Find The App - Select - Option to Downlaod Container

# Week 9:
Final Proposal:
1. Welcome to our Fashion AR App!
- Explore the possibilities of augmented reality technology in garment manufacturing. Our app allows you to visualize garments in 3D and preview them on a human body, facilitating the design process and enhancing collaboration.
2. Key Features:
- 3D Garment Visualization: Seamlessly visualize garments in augmented reality, gaining valuable insights into their fit and appearance on a human body.
- Efficient Design Process: Streamline the garment design process by experimenting with different styles and configurations in real-time, saving time and resources.
- Personalized User Experience: The Login Page provides access to personalized features and settings, ensuring a tailored experience that meets your specific needs.
3. Secure Account Management:
- Rest assured that your login credentials are securely stored within the app. Manage your account details and preferences with ease, empowering you to stay in control of your manufacturing workflow.

# Week 10:
Final Proposal Feedback, Yian:
1. MetalAPI. 
2. Apply Shaders and create 3D graphics. 
3. Connect Internally if possible.

# Week 11:
- Now that I can access my 3D models, I have added the feature to rename and deleted the 3D models users do not want stored on their app.
- I have also added an account view that shows the name and phone number of the person using the app. You also can upload your photo in your profile. 
- The bug here is that everything restarts once you close the app.
- Future Plans:
1. Rigging the 3D models to Augment the human body. 
2. Work on the UI of the app.

# Week 12:
- I have learned that rigging within the app cannot be done. I might work on this later, but for the time constraints, I will not be adding the rigging feature to this app.
- I want to make a JSON file now that stores the data of users including username, phone number, and profile picture.

# Week 13:
- Finally, users can now log into the app, and their profile information is stored within a JSON file. This data is now restored every time you log in.
- I am still unable to change photos of my 3D list thumbnails.

# Final Project - Stitchscape

1. Executive Summary
- Objective: Introduce Stitchscape designed to revolutionize the fashion industry by enabling users to scan garments and visualize them on human bodies using AR technology. This solution aims to enhance the buying and merchandising process by providing a more interactive and accurate representation of clothing items.
- Target Audience: Merchandisers, fashion designers, and retail buyers, with potential expansion to individual consumers interested in online shopping.
2. Project Description
- Problem Statement: Traditional garment selling and buying processes often involve physical samples, which can be time-consuming and costly. Additionally, buyers may struggle to visualize how garments look on different body types without actual try-ons.
- Proposed Solution: Develop a mobile application that uses 3D scanning to create digital replicas of garments and employs AR technology to superimpose these garments onto human bodies. This app will allow users to see how clothing items fit and look from various angles virtually, thereby improving decision-making efficiency and reducing the need for physical samples.
3. Technology Overview
- 3D Scanning Technology: Using swift Xcode, this app will allow you to choose one single object and scan the garment from a 360 degree view from top, bottom and middle.
- Augmented Reality Platform: The 3D scan will then be stored on the home page of the app which will allow you to augment on human bodies. You can take pictures and share them with others.
- Software Requirements: SwiftUI, ARKit, RealityKit, SceneKit, Lidar, Blender(for now)
- Hardware Requirements: Needed hardware includes iPhone, iPad, etc. 
4. Market Analysis
- Industry Overview: The fashion industry is rapidly embracing digital technologies, driven by the growing trend towards e-commerce and virtual experiences. The recent global events have accelerated the shift from brick-and-mortar stores to online shopping, highlighting the need for innovative solutions that enhance the digital consumer experience. Technologies such as AR, VR, and 3D scanning are becoming essential as they offer consumers interactive and personalized shopping experiences from the comfort of their homes.
- Competitive Analysis: Several apps and technologies currently offer virtual try-on features, such as ModiFace and Zeekit. What sets your app apart is the combination of high-precision 3D scanning with advanced AR capabilities. This allows for a more accurate representation of how garments look on various body types, improving user satisfaction and reducing return rates. Additionally, the app's user interface is designed to be intuitive, catering to tech-savvy consumers and simplifying the adoption process for less tech-oriented users. Speed is another competitive edge, as the app provides real-time feedback, allowing for quick decision-making.
- Target Market: The primary market segments for this app include:
-- Geographical Regions: Initially focusing on major fashion hubs such as the United States, Europe, and parts of Asia like Japan and South Korea.
-- Business Size: Targeting both large retail chains and independent fashion designers who are looking to offer innovative shopping experiences to their customers.
-- Consumer Demographics: While the primary users are merchandisers and fashion retailers, a secondary market includes tech-savvy millennials and Gen Z consumers who prefer online shopping.
5. Conclusion
This app not only meets the demand for innovative digital solutions in the fashion industry but also enhances the buying and selling process by offering high precision and interactive try-on experiences. It aligns with current technological trends and market demands, setting the stage for a transformative impact on how consumers and merchandisers interact with fashion products.
9. Appendices
- [Figma File](https://www.figma.com/file/nvWKbNtVs2Fre54sBXujHg/Untitled?type=design&node-id=0%3A1&mode=design&t=aretFveN7g902Gzk-1)
- Technical Diagrams: 
<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/6d0aa828-b735-4bbf-85a2-eef63bc359a3" width="250"/>

<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/7a34f99e-585b-4f3b-bd70-42656c3d8993" width="250"/>

<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/193c8d32-16ec-478d-a22a-112ce71aee11" width="250"/>

<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/2a5fd0ed-cf51-44ce-b0ea-1d6a7a5de406" width="250"/>

<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/24ffc8cc-23c5-4934-af11-9eb7ff770561" width="250"/>

<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/7d780d21-ea92-4b30-ab23-54fd4ca607c6" width="250"/>

<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/1b6dec74-956d-4c9d-ad66-74785f3693e5" width="250"/>

<img src="https://github.com/molab-itp/content-2024-01/assets/144267981/7c099c8a-0ae2-42a8-9155-3e69e445904e" width="250"/>


