# ARTINERARY CONTEXT DIAGRAM

![Context diagram](https://github.com/user-attachments/assets/a17d9baa-a6cc-4361-9d1c-05f961a3eb0a)




# User Personas

## Art Enthusiasts & Explorers
Art Enthusiasts are users who seek out locations and events centered on specific artists, styles, or designers. They may range from knowledgeable art lovers to curious newcomers who simply want to explore cultural hotspots. They actively engage with content by favoriting locations, reviewing them, and building curated itineraries for deeper, personal enjoyment. They may also create events to build a community of like minded people, either to interact with other art enthusiasts or to share their love of art with others so that they too get drawn towards art.

## Aesthetic Photo Cravers
Photo Cravers include influencers or casual users who look for visually striking spots to match themes, aesthetics, or social media content. These users often focus on how a venue or artwork looks rather than its historical or cultural importance. They benefit most from features like searching curated locations, viewing itineraries, and sharing favorite event spots that enhance their personal or online image.

## Wanderers
Wanderers are more spontaneous and prioritize fun, easy group activities without necessarily focusing on the art itself. They may look for free or low-cost locations, events that bring friends together, or new local spots to casually explore. Their engagement is often focused on sightseeing, joining public events, and using itineraries for quick activity planning.

## Administrator
Administrators serve as facilitators and moderators to maintain quality and trust on the platform. They introduce verified data from official sources, monitor user-generated content for accuracy or appropriateness, and enforce policies to keep the community respectful and safe. By shaping the Artinerary ecosystem, they ensure diverse users—from enthusiasts to wanderers—have a reliable experience.

***

# EPICS

## Registration and Account Management

Users can register for Artinerary with an email address and password. They can sign into the site with the credentials they set. Users can enter and manage profile information.

- As a user, I want to be able to **create an account** using email address and password.  
- As a user, I want to be able to **sign in** to Artinerary with my account information.  
- As a user, I want to be able to **reset my password**.  
- As a user, I want to be able to **delete my account**.  
- As a user, I want to be able to **create and edit my Artinerary profile**.  

***

## Manage & Review Art Locations

Users can favorite art locations they want to remember. Users can add new art locations and manage their information. Users can add and manage reviews of art locations. 

- As a user, I want to be able to **view** the art locations on an interactive map.
- As a user, I want to be able to **favorite and unfavorite** an art location.  
- As a user, I want to be able to **see my favorite** art locations.  
- As a user, I want to be able to **add and edit new art locations**.  
- As a user, I want to be able to **add, edit, and delete a review** on an art location.  

***

## Build & Manage Itineraries

Itineraries help users plan their art journeys by adding, reordering, or removing specific locations. They can create custom itineraries manually with notes or generate them using AI, and save or unsave itineraries as needed for easy reference.

- As a user, I want to be able to **create a personal itinerary** using a notes-like feature.  
- As a user, I want to be able to **create a personal itinerary using GenAI**.  
- As a user, I want to be able to **manage locations in an itinerary** (add, reorder, delete).  
- As a user, I want to be able to **save/unsave a specific itinerary**.  
- As a user, I want to be able to **view the list of itineraries** I have saved.  

***

## Create, Manage & Share Events

Users can create events with detailed descriptions, including stops and logistics, and update or delete them as needed. Events can be public or private, shared with others via usernames, email, or a link, while also allowing invites and favorites for quick access.

- As a user, I want to be able to **create events** with a title and description (including stops and details).  
- As a user, I want to be able to **update** the details of events I have created.  
- As a user, I want to be able to **delete** the events I have created.  
- As a user, I want to be able to **toggle event visibility** between public and private.  
- As a user, I want to be able to **view the events** I have created.  
- As a user, I want to be able to **view events I have registered to**.  
- As a user, I want to be able to **deregister from an event** I have registered to.  
- As a user, I want to be able to **invite other users** by entering usernames or email IDs.  
- As a user, I want to be able to **star/unstar an event**.  
- As a user, I want to be able to **view my starred events**.  

***

## Chat Functionality

Artinerary includes real-time chat features that allow users to communicate with others through event-specific group chats or private one-on-one conversations. To ensure safety, messages can be reported if inappropriate.

- As a user, I want to **participate in group chats** linked to events to discuss and share information.  
- As a user, I want to have **private one-on-one chat** functionality with other users. 
- As a user, I want to **send and receive real-time messages** within chats.  
- As a user, I want to **report inappropriate messages** to maintain a safe community.  

***

## Reporting Content

Users can play a part in maintaining quality and safety on the platform by reporting inaccurate information about places or inappropriate activity by other users. These reports contribute to keeping Artinerary reliable and safe for everyone.

- As a user, I want to **report places with inaccurate details**.  
- As a user, I want to **report users with inappropriate activity** in (group chats, P2P chats, reviews).  

***

## Administrator Features

Administrators oversee platform quality by curating venue data, monitoring reports, and enforcing community guidelines. They can seed new venue information from trusted sources, flag problematic users, and remove harmful or non-compliant content when necessary.

- As an administrator, I want to **seed initial venue listings** from authoritative sources (e.g., NYC Open Data).  
- As an administrator, I want to **review all user reports** (venues and users) for quality and integrity.  
- As an administrator, I want to **flag user accounts** based on report severity.  
- As an administrator, I want to **permanently delete content or accounts** posing security, copyright, or safety risks.