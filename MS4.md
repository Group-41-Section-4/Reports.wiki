# Descriptions

## Description of the problem
Sometimes students, professors, and university staff forget to bring an umbrella to campus. As we all know, Bogotá’s weather is famously unpredictable, it can change in a matter of minutes. That’s why we propose developing an app to rent umbrellas, similar to the rental bicycles available outside the campus.

The main idea is to offer a convenient solution for rainy days, allowing people to move between buildings without getting wet. The app could use NFC or other authentication methods to unlock an umbrella from a physical stand.

We could install multiple umbrella stations at the most crowded points on campus, making them accessible to everyone. While this concept could eventually be applied citywide, the university would be the perfect starting point to test and refine the system.

## Description of the solution

### UmbrellaGo  

**UmbrellaGo** is a mobile application that allows users to rent umbrellas from different stations across campus, making it easier to move between buildings without getting wet.  

---

### Features  

**Authentication**  
- **Login screen**: users can sign in with their email/username and password.  
- **Sign-up screen**: requires first name, last name, age, email, and password.  

**Main Navigation** 
- **Homepage**:  
  - Interactive map with umbrella stations  
  - Button to reserve an umbrella  
  - Access to booking history  

- **Side menu**:  
  - Profile details  
  - Notifications  
  - Booking history  
  - Payment options  

**User Profile** 
- Profile picture  
- Name  
- Email  
- Password settings  
- *Delete account* button  

**Notifications** 
- List of all alerts  
- Button to clear notifications  

**Booking** 
- **Booking pop-up** (overlaying the homepage):  
  - Button to start a reservation  
  - Booking confirmation using **NFC** or **QR code**  
  - Button to end the booking  
  - Input field to report damage  

**Payments**
- **Payment methods page**:  
  - List of saved payment options  
  - Button to add a payment method  

- **Add payment method screen**:  
  - Fields for card number, expiration date, CVC  
  - Alternative payment methods  
  - *Save* and *Cancel* buttons  

**Booking History** 
- List of past reservations with:  
  - Date  
  - Origin  
  - Destination  


# Extra Persona
This is our Analytics persona. In this case, we selected "Alexander" a Marketing Director of the Universidad de los Andes. He seeks to obtain insights from the students information.
<img width="1551" height="1801" alt="A  Persona drawio" src="https://github.com/user-attachments/assets/61172c80-aead-4cbd-bc87-690673abe589" />

# PAS (Problems, Alternatives, Solutions)
---

### 1. Forgetful Student
- **Problem:** A student often forgets her umbrella and ends up soaked on the way to class, which makes her uncomfortable and sometimes late.  
- **Alternative:** She checks the sky before leaving, checks the forecast apps, or buys a new umbrella on the street.  
- **Solution:** An app that lets her quickly rent an umbrella from the nearest stand on campus and return it later at any station.  

---

### 2. International Student
- **Problem:** An international student doesn’t always understand local weather patterns, so she often gets caught by surprise when it rains.  
- **Alternative:** She tries to wait under a roof until the rain stops, or just walks quickly and gets wet.  
- **Solution:** An app that sends rain alerts and shows available umbrella rentals around campus, helping her avoid unexpected rain.  

---

### 3. Public Transportation User
- **Problem:** A student who uses public transportation cannot carry an umbrella because if he uses it, he has nowhere to put it, and if he carries it, he might get other people wet.  
- **Alternative:** He carries a plastic bag to store the umbrella there.  
- **Solution:** Rent an umbrella that can be left at the bus station.  

---

### 4. Quick Campus Trip
- **Problem:** A student doesn’t have an umbrella and it starts to rain; he needs to go quickly to another building but doesn’t want his bag to get wet.  
- **Alternative:** He can run and protect his bag with his body, but he will get wet.  
- **Solution:** An app that lets him rent an umbrella fast for that trip.  

---

### 5. Student Carrying Many Things
- **Problem:** A student is carrying many things in their hands and backpack just as it starts raining. They didn’t bring an umbrella because they didn’t want to deal with the extra weight.  
- **Alternative:** They must run to class and risk their materials getting soaking wet.  
- **Solution:** The app allows them to rent an umbrella so their materials stay dry while they get to class.  

---

### 6. Exam Situation
- **Problem:** A student has an exam at the other side of campus when it starts raining. She must arrive quickly, or the professor won’t let her in.  
- **Alternative:** She runs through the rain, arrives soaked, and risks getting sick.  
- **Solution:** She rents an umbrella through the app and gets to her exam quickly and dry.  

---

### 7. Professor Situation
- **Problem:** A professor has a high-value laptop and important papers to work on, but it starts raining unexpectedly on the way to class, and he's worried about his materials getting wet. 
- **Alternative:** He can either run and risk damaging his laptop and documents or wait for the rain to stop, which might make him late for their lecture.
- **Solution:** An app that allows him to quickly rent a durable umbrella to protect his valuable belongings on their trip across campus.

---

### 8. Student That lives in Campus Situation
- **Problem:** A student lives on campus and has an umbrella, but they often forget to take it with him when he leave his dormitory and get caught in the rain.  
- **Alternative:** He has to go all the way back to his room to get his umbrella, which wastes time and is inconvenient, especially if he is already far from his dormitory.
- **Solution:** An app that provides a convenient and readily available umbrella rental service, eliminating the need to remember to carry his own umbrella. 

---

# Context Canvas

![Context Canvas](https://github.com/user-attachments/assets/8247a126-b04a-4552-b1be-e41d8c617421)


# Business Questions
---

## TYPE 1 – Technical Performance
**Q:** What is the failure rate of the NFC tap when unlocking an umbrella?  
**Justification:** This is a Type 1 question because it focuses on the **technical performance** of the app. The information is useful for the **development team** to detect errors in the NFC functionality and improve reliability.  

---

## TYPE 2 – Direct User Experience
**Q:** How many umbrellas are currently available at the station nearest to the user?  
- **Justification:** This is a Type 2 question because a **user** would be interested in knowing where to find an umbrella without walking between stations in the rain.  

**Q:** Is it likely to rain in the user’s current location within the next hour?  
- **Justification:** This is a Type 2 question because it directly **improves user experience**. The user benefits from knowing if it will rain soon so they can decide whether to rent an umbrella, making their daily interaction with the app more useful.  

**Q:** How many kilometers has the user avoided walking in the rain?
- **Justification:** This is a type 2 question because the information can be displayed to the user, highlighting the app’s usefulness. Presenting this data through a dynamic graph, showing how many kilometers were avoided over different time periods, would further emphasize the app’s value.

---

## TYPE 3 – Business / Analytics Insights
**Q:** Which feature are the users using more for renting: NFC or QR code?  
- **Justification:** This is a Type 3 question because knowing which feature is most used would help the **development and business team** decide which feature to prioritize and maintain in future iterations.  

**Q:** What are the top 3 most frequently used features of the app?
- **Justification:** We consider this a type 3 question because identifying the three most frequently used features helps the development team refine and optimize them, ultimately enhancing the overall user experience.

---


# VD Map
Link for a better visualization: [VD Map](https://lucid.app/lucidspark/f62938cb-8862-4735-8fb0-1a8c88de8079/edit?viewport_loc=-3148%2C-1644%2C7490%2C3560%2C0_0&invitationId=inv_b1d74040-06b9-400f-92a5-6c2314d208f9 )
### VD Map - Elements
<img width="6676" height="2393" alt="Convenciones" src="https://github.com/user-attachments/assets/bc48bfd7-2edd-437a-b25f-5ce6b60f6efe" />

### Map
<img width="6471" height="3893" alt="DiagramaVD" src="https://github.com/user-attachments/assets/a98c9070-0ed2-42ca-a1ee-7cdffcb74424" />
![Desarrollo ágil](https://github.com/user-attachments/assets/71f1404b-07c1-4072-8a58-ad408aa9a285)

