...

### Interview with Shops:
[Interview Shops_Café.xlsm](https://github.com/user-attachments/files/24359345/Interview.Shops_Cafe.xlsm)



### Interview with Students: 
To get a deeper understanding of how students actually learn, we conducted a structured interview and asked in detail where they study, how often they leave their home, and what kind of learning environment they look for (noise level, location, exam phase, etc.). Around two thirds of respondents said they regularly go outside to study, with most of them choosing university libraries or dedicated study rooms, while cafés are only used by a small fraction despite their potential as flexible spaces. The data also showed that all interviewed students at some point struggle to find a suitable place, especially during exam periods when libraries are full and seats are hard to get. Even outside exam season, noise level, crowding and uncertainty about available spots were recurring problems, so students often end up staying at home although many of them would actually prefer an external learning space that supports focus and motivation.

[Interview Students_Café.xlsm](https://github.com/user-attachments/files/24359346/Interview.Students_Cafe.xlsm)


### Interview other CITIES !!!







### Subscription Competitors: (Michael Gradl)
In our analysis of potential revenue streams, platforms with similar two-sided models such as OpenTable, Too Good To Go and TheFork served as important benchmarks. These services typically charge partner venues either a fixed fee per booking or a commission on the transaction value, rather than billing end customers directly.
Looking at their models in detail, a commission of around 15% on the deal value appears both common and acceptable in the market, with Too Good To Go and comparable restaurant-booking platforms operating in this range. For our concept, this supports the idea of offering the app free for students while charging cafés a low, percentage-based fee of roughly 15% per booked learning session.

[Subscription Competitors_Café.xlsm](https://github.com/user-attachments/files/24356794/Subscription.Competitors_Cafe.xlsm)


### Problem Statement: (Angela Wang)
The interview analysis highlights that many students experience persistent motivation difficulties when studying, which show up as procrastination, delayed task start and problems maintaining concentration over longer periods. As a self-regulation strategy, they deliberately change their environment and move to external learning spaces such as libraries or cafés to create a psychological separation between leisure and academic work and to trigger a focused “study mode”.
Libraries are widely used for long, concentrated study sessions because they offer a quiet, structured environment and the presence of other students who are also working productively. Yet, especially during exam phases, libraries often reach full capacity, making it hard or impossible to find a place; in those cases students are forced to return home, where focus and motivation drop, and libraries are also not ideal for activities that require speaking out loud.
Cafés, in contrast, are mainly chosen for shorter or more spontaneous sessions thanks to their proximity, flexible opening times and the availability of food and drinks, which can increase commitment to use the time productively. At the same time, café use is associated with financial costs, subtle pressure to keep consuming and uncertainty about whether prolonged studying is actually welcome, so students lack reliable guidance on which spaces fit their needs and often have to interrupt or abandon study sessions despite the motivational benefits of external locations.

[Problem Statement_Café.xlsm](https://github.com/user-attachments/files/24357047/Problem.Statement_Cafe.xlsm)


### Market Size: (Michael Gradl and Angela Wang)
For the café side of our product, we estimated the potential market size using a PAM–TAM–SAM–SOM logic. Starting from all cafés in Germany and an average student spend of about 9 euros for coffee and cake, combined with an assumed 15% commission on roughly 200 open days per year, we arrive at a PAM of 3.6 billion euros per year; both the 200 open days and the two 50% filters (student‑friendly cafés and students who would study in cafés) are deliberately very conservative assumptions.
By then focusing on cafés in the 13 largest student cities, applying these conservative 50% filters and factoring in realistic adoption and install rates for productivity as well as food & drinks apps, this potential narrows down to a TAM of 15 million euros, a SAM of 1.2 million euros and a SOM of 350 thousand euros per year, which appears attainable for our concept in the medium term.

[Market Size_Café.xlsm](https://github.com/user-attachments/files/24356795/Market.Size_Cafe.xlsm)


### Occupancy Tracking Tools: (Michael Gradl)
Several technical options for tracking café occupancy were evaluated, including sensor‑based, camera‑based and automated counting systems, but many of these turned out to be too complex and too expensive for everyday use, especially in smaller cafés. Instead, a very simple and low-cost solution is proposed: café owners regularly enter their current occupancy level themselves via a lightweight interface, so students receive reliable, up‑to‑date information about seat availability.
Café owners already have a strong interest in ensuring that students who come specifically to study actually find a place; otherwise those students will be frustrated and unlikely to return. By shifting responsibility for occupancy information directly onto the café operators, the system becomes cheaper than any technical estimation and more accurate, because it relies on the people who know their space best.
 
[Occupancy Tracking_Café.pdf](https://github.com/user-attachments/files/24357132/Occupancy.Tracking_Cafe.pdf)



### Profit and Loss: (Michael Gradl and Angela Wang)


[Profit and Loss_Café.xlsm](https://github.com/user-attachments/files/24357067/Profit.and.Loss_Cafe.xlsm)


### Final Pitch: PDF
[Final Pitch_Concentral.pdf](https://github.com/user-attachments/files/24358992/Final.Pitch_Concentral.pdf)




## Our App
At the very beginning, our team called itself “No IT” because none of us had a computer science background, yet we were expected to build an app prototype. Over time, we dove into programming step by step, experimented a lot and repeatedly rebuilt parts of the project. Along the way, we not only got the prototype working, but also learned an enormous amount about modern web technologies and product development. Today, we can proudly say that this project has massively expanded our horizon and given us skills we would never have expected at the start.

### Code: (Michael Gradl & Angela Wang)
The core app is built with TypeScript and React, giving the codebase strong type safety and a clean, component‑based architecture for cafés, bookings and user profiles. State is handled via hooks and the Context API, combined with memoization and optimistic updates so actions like favoriting or booking feel instant while syncing in the background. Data and authentication are powered by Supabase with PostgreSQL, using relational tables and Row Level Security to keep user data isolated and secure from the start. The whole frontend is bundled with Vite and deployed as a static build, which makes it lightweight, fast and easy to scale.


### Website: (Michael Gradl) 
The website is a Progressive Web App with a mobile‑first TailwindCSS layout that feels close to a native app on phones but stays clear and spacious on desktop. Students use an interactive Leaflet/OpenStreetMap view with instant search to discover suitable study cafés, while a separate dashboard lets café owners manage bundles and capacity without distraction. Offline caching, installability and web push notifications make the experience smooth in everyday use, and the site is built and optimized with Vite, then deployed on Netlify’s global CDN for fast loading worldwide. Supabase handles the backend side of the website, including authentication and data storage for cafés, bookings and favorites.

https://www.netlify.com
https://supabase.com


### View the Code via GitHub:
https://github.com/MichaelGradl/Concentral/blob/main/README.md

### View the App via Netlify: 
https://concentral.netlify.app

You can either choose the following Log-Ins or just create your own ones:

1. STUDENTS Log-In:
s@hm
1234567

2. CAFES Log-In:
c@hm
1234567

