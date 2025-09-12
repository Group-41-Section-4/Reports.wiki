# MS6 Deliverables
## Value Proposition
Our slogan: "Save time and stay dry on any journey"

Sombri-Ya offers a convenient, on demand umbrella rental service across campus, ensuring users stay dry without carrying an umbrella. With easily accessible stations and NFC/QR code authentication, users can quickly rent and return umbrellas as they move between buildings.

Why "Sombri-Ya" is different than the other solutions:

1. _**Convenient and accessible:**_ Umbrella stations at high traffic campus spots make it easy to grab an umbrella anytime.
2. _**Simple and fast:**_ Quick reservations and returns through an intuitive app.
3. _**Sustainable and affordable:**_ Shared, reusable umbrellas reduce waste and cost.
4. _**Easy integration:**_ Quick adaptability into daily life with personalized features.
5. _**Scalable:**_ The model can expand beyond the university to the city.

"Sombri-Ya" saves time, keeps users dry, and provides an eco friendly alternative to traditional umbrela ownership.

## UI/UX Design

### Prototipo de Figma
https://www.figma.com/proto/EKTWCB3OXkX4aNJ3Dq4345/UI?node-id=10-28&t=DBy4fNw4O4Oi8MVm-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=10%3A28&show-proto-sidebar=1

### Flow diagram within the app

![Imagen de WhatsApp 2025-09-12 a las 13 59 00_e6463f07](https://github.com/user-attachments/assets/cb60c276-1bf8-4847-85fe-6a674985d6b3)

### Decisions

**Font:** We chose _Roboto Slab_ because it is a clean, easy-to-read font that will make the app accessible to most people, including dyslexics. Additionally, we chose _Hepta Slab _ for titles because it really draws the eye to it when it is present in a window in the app.

<img width="890" height="433" alt="image" src="https://github.com/user-attachments/assets/34ec008b-2c81-4b8f-881a-e7d1c4f7fbde" />



**Color palette:** We chose color __#28BCEF__ (sky blue) since it evokes the sky and, thus, helps associate the app with the weather. Additionally, red __#FC5152__ was chosen since it really pops up on the screen and guides the users eyes to the call-to-action buttons we want them to press. Moreover, we chose yellow _#FCE55F_ because it plays well with the aforementioned colors and is an essential part of out logo that evokes a raincoat. Finally, blue _#001242_ (dark blue) was chosen because that is the color of the raindrops on out first screen and it brings to memory rain falling from the sky.

<img width="336" height="187" alt="image" src="https://github.com/user-attachments/assets/2c37d118-3db7-4333-acba-30d1dcf17fca" />

**Icons:**
* The icons bellow are going to be used to show the user the stations where umbrellas are available (blue icon) and those where they are not (grey).

<img width="52" height="87" alt="image" src="https://github.com/user-attachments/assets/03f4caf8-d484-42c0-8504-854b7e56f9b8" />

* The next icon is the call-to-action button which will be used to guide the user to the rent an umbrela window. 

<img width="39" height="35" alt="image" src="https://github.com/user-attachments/assets/ca981724-2be9-4460-8319-a691a314f6b5" />

* Bellow the tentative icons for the app thumbnail can be seen. They contain a keyword from the app name and raindrop

<img width="377" height="166" alt="image" src="https://github.com/user-attachments/assets/91636b84-7edb-4c47-b1f4-c988aecac9df" />

**Images:**

<img width="702" height="507" alt="image" src="https://github.com/user-attachments/assets/5c30282a-a008-4345-98cc-7b352f784183" />

**Canva:** https://www.canva.com/design/DAGytfxvWPg/b_MV1asu2zr2YS9XjSEmqw/edit?utm_content=DAGytfxvWPg&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

## Navigational Patterns


### 1. Onboarding & Authentication
- **Pattern:** Linear navigation (step-by-step flow).
- **Screens:** 
  - Splash → Sign Up → Login → Home.

---

### 2. Primary Navigation (Home + Map)
- **Pattern:** Bottom navigation bar + Floating Action Button (FAB).
- **Details:** 
  - Map-based Home is the central hub.
  - FAB at the bottom center for the main action (Rent umbrela).

---

### 3. Station & Rental Flow
- **Pattern:** Hierarchical drill-down navigation.
- **Details:**
  - Home (map) → Station details (Home2) → Rental (NFC activation).

---

### 4. Secondary Navigation (Drawer / Side Panel)
- **Pattern:** Navigation drawer for less-frequent but essential options.
- **Options available:**
  - Configuration
  - Reservation history
  - Payment methods
  - Subscription
  - Help

---

### 5. Account & Settings
- **Pattern:** Stack navigation (list → detail).
- **Examples:**
  - Reservation history → detailed list.
  - Configuration → user settings.
  - Notifications → alerts list.
  - Account → profile details.
  - Help → FAQs, tutorials, contact.

---

### 6. Payment Methods
- **Pattern:** Carousel selection.
- **Details:** 
  - Users swipe between cards (e.g., credit cards, NuBank).

---

### 7. Subscription Flow
- **Pattern:** Wizard-like linear flow.
- **Details:** 
  - Select subscription plan → confirm → manage.

---

