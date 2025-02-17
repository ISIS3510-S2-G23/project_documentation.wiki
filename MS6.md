## Micro-Sprint 2.6

### Value proposition

Our solution stands out from existing alternatives by providing a centralized and accessible platform for users to find and share recycling points in their city. Unlike other apps that rely solely on institutional data, our app allows users to actively contribute by adding, verifying, and updating information in real time.  

Additionally, the application enhances the user experience by enabling easy searches for recycling points through filters and material categorization, allowing users to quickly find the right option for their needs. It also includes a rewards and incentives system to encourage participation and engagement within the community.  

Another key aspect of our solution is its focus on sustainability and awareness. Beyond simply providing recycling information, our app educates users on best practices and responsible habits. In this way, our app not only helps individuals recycle but also contributes to creating a positive social and environmental impact.

### UI/UX design aspects

#### color palette

<img width="450" alt="image" src="https://github.com/user-attachments/assets/8e7e88e6-eaba-4b55-88a4-0a28c25efdaf" />

The palette was built based on different UX color theories and aspects listed above:

* Psychological Color Associations: Each color in the palette conveys a specific meaning that aligns with environmental awareness and trust:
> Greenish tones (EBF2AE, DBF4A7, D5F9DE): Often associated with nature, sustainability, and eco-friendliness. These colors evoke a sense of renewal and growth.
> 
> Blueish/purpleish tones (7D84B2, 8FA6CB): Linked to trust, reliability, and calmness. These shades give the app a sense of credibility and stability, reinforcing its role in sustainability and responsible practices.

* Analogous Color Theory: The palette leans towards an analogous scheme, where colors are next to each other on the color wheel (blues, greens, purples). This creates a harmonious and visually pleasing effect, making the UI feel smooth and cohesive.

> <img width="350" alt="image" src="https://github.com/user-attachments/assets/d228a8f2-11ce-4643-88a4-4e3c52761c25" />
> 
> Analogous colors are one next to another in the color wheel, they are very proximate, in this case selected colors are shown with a red arrow

* Cool Color Dominance: The predominance of cool colors (greens and blues) fosters a calm, refreshing, and trustworthy experience. It avoids the intensity of warm colors (reds, oranges) that can feel overwhelming or urgent.

> <img width="350" alt="image" src="https://github.com/user-attachments/assets/cbbafb37-e2a5-47f1-a472-81943c572dd8" />
> 
> Cold colors are considered the ones on the left side of the color wheel divided by the red line, warm colors are the ones above the right side

#### fonts

Since texts in our app are not long, we consider using a rounded font such as **Poppins**, it is known to be visibly attractive but not easy to read in large texts, but we evaluated the max length in our app and it seems not to affect accessibility (texts are eysy to read). A demonstration of the font is the following:

> <img width="350" alt="image" src="https://github.com/user-attachments/assets/70f684a5-a156-417d-a9bb-4ac1881e2537">

#### icons and images

Basing on _Material 3 design system_, we decided to use the icons of the design system, they can be found in [this link](https://fonts.google.com/icons). Material design system icons are simple, modern, and friendly. Since each icon is created using our design guidelines to depict in simple and minimal forms the universal concepts used commonly throughout a UI, UX/UI principles are ensured.

Since the app theme is modern and light, we opt for using simple vector images for assets, being characters that are modernly designed and that has the same color palette as selected. Images can be found in [this folder](https://uniandes-my.sharepoint.com/:f:/g/personal/j_mercado_uniandes_edu_co/EhBQsTIdn5xKlWkuuqE5LfAB5RJXr1jiTSpe2-H2PXLf3A?e=x6t0xK). 
> DISCLAIMER: BG folder stands for images with background, and WBG for images wothout background

#### UI prototype

The prototype can be tested in the next [link](https://www.figma.com/proto/1JrQdX137w8g2R1CXgbhBp/App-Recicle%2FUpcycle?node-id=8-17&p=f&t=m24NzUpE9iaZ8cc6-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=8%3A17).

#### navigational patterns

For a mobile app, it is recommended using a linear navigation pattern or a hierarchical pattern, it is possible to use both on a mixed linear-hierarchical pattern, and that is the pattern we opt for.

Linear navigation is used on the first screens: Walkthrough, login/signup, hierarchical navigation can be seemed in the navbar on the home page and other tabs in the navbar, also, making a post can be accessed through any of the tabs but not all the tabs could be accessed in the make a post screen, being hierarchical.

A diagram of a mixed linear-hierarchical pattern is above:

> <img width="350" alt="image" src="https://github.com/user-attachments/assets/d4b4735d-fd63-4eb5-97e5-1d120149c8f3">

Navigation model is the following:

> <img width="1100" alt="image" src="https://github.com/user-attachments/assets/3c2fa4c2-d0ed-4145-b5e6-4c4484ed9e11">


