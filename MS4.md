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

## 1. Absent-Minded Student
**Problem:** A student often forgets her umbrella in the dorm and ends up soaked on the way to class, leaving her uncomfortable and sometimes late.  
**Alternative:** Look at the sky and hope for luck, check weather apps, or buy cheap umbrellas on the street.  
**Solution:** An app that allows her to rent an umbrella anywhere on campus and return it at another station when she no longer needs it.  

---

## 2. International Student
**Problem:** An exchange student isn't used to the local weather patterns, so rain often surprises her.  
**Alternative:** She waits under a roof until it stops or resigns herself to getting wet while walking.  
**Solution:** An app that sends rain alerts and shows her where to find available umbrellas nearby.  

---

## 3. Public Transportation User
**Problem:** A student riding the bus or subway doesn't want to carry a wet umbrella that might inconvenience others.  
**Alternative:** Store the umbrella in a makeshift plastic bag.  
**Solution:** An app that allows you to rent an umbrella and drop it off at the transit station.  

---

## 4. Short Trip on Campus
**Problem:** A student needs to move quickly between two buildings just as it starts to rain, and doesn't want their backpack to get soaked.  
**Alternative:** They run, covering themselves with their clothes or backpack, but arrive wet anyway.  
**Solution:** An app that allows them to borrow an umbrella in seconds for a short trip.  

---

## 5. Busy Hands
**Problem:** A student is carrying folders, a backpack, and bags and didn't want to add the weight of an umbrella. Suddenly, it starts to rain.  
**Alternative:** They run to the nearest building, risking getting their things wet.  
**Solution:** With the app, they can rent an umbrella at the nearest station and protect their belongings.  

---

## 6. On the Way to an Exam
**Problem:** A student needs to get to the other side of campus to take an exam, but it starts to rain heavily. If she's late, she'll miss the exam.  
**Alternative:** She runs through the rain, arrives soaked, and risks getting sick.  
**Solution:** Using the app, she quickly gets an umbrella and arrives dry and on time for the exam.  

---

## 7. Professor with Valuable Materials
**Problem:** A professor is carrying her laptop and important documents when it suddenly starts to rain. She's afraid they'll be ruined.  
**Alternative:** She rushes off or waits for it to stop, which delays her.  
**Solution:** The app gives her immediate access to a sturdy umbrella that protects both the professor and her belongings.  

---

## 8. Campus Resident
**Problem:** A student lives on campus and has an umbrella, but often forgets it in the dorm. When she's away, she can't get back to it.  
**Alternative:** She returns to the dorm to get it, wasting time.  
**Solution:** An app that makes it easy to rent an umbrella anywhere, without having to carry her own.  

---

## 9. Night Student
**Problem:** A student finishes late at the library and must return to her dorm. The rain suddenly starts, and she doesn't want to wait alone until midnight.  
**Alternative:** She stays under a roof until it stops, arriving too late, or walks in the rain, risking illness.  
**Solution:** The app allows her to rent an umbrella from the nearest location and walk safely and dryly to her dorm.  

---

## 10. Administrative Staff
**Problem:** A university employee must transport documents between buildings, but the rain threatens to ruin them.  
**Alternative:** She tries to protect them with her jacket or makeshift bags.  
**Solution:** With the app, she can rent a large umbrella and travel without risking her equipment.  

---

## 11. Presentation Partners
**Problem:** Two students are going together to present a project, but only one brought an umbrella. Sharing an umbrella means they both arrive a little wet.  
**Alternative:** They walk side by side under the same umbrella or run, arriving disheveled.  
**Solution:** The app allows them to quickly get an extra umbrella so they arrive dry and presentable.  

---

## 12. Cyclist or Scooter
**Problem:** A student is riding a rented bike or scooter and is caught in the rain, making it difficult to continue.  
**Alternative:** They stop to wait for it to pass or continue getting wet and risk slipping.  
**Solution:** They park their vehicle at the nearest parking spot, rent an umbrella, and continue walking safely in the rain.  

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

**Q:** How much money has the user saved by using a monthly plan instead of pay-per-use service this month?  
- **Justification:** Is information that the user wants to know in order to realize the usefulness that it is the subscription.

**Q:** How many kilometers has the user avoided walking in the rain?
- **Justification:** This is a type 2 question because the information can be displayed to the user, highlighting the app’s usefulness. Presenting this data through a dynamic graph, showing how many kilometers were avoided over different time periods, would further emphasize the app’s value.

---

## TYPE 3 – Business / Analytics Insights
**Q:** Which feature are the users using more for renting: NFC or QR code?  
- **Justification:** This is a Type 3 question because knowing which feature is most used would help the **development and business team** decide which feature to prioritize and maintain in future iterations.  

**Q:** What percentage of users has activated the option of entering using biometric authentication?
- **Justification:**  It allows developers to know how important and used is the feature of biometric authentication. This is important to know how the users utilize the feature.

**Q:** What are the top 3 most frequently used features of the app?
- **Justification:** We consider this a type 3 question because identifying the three most frequently used features helps the development team refine and optimize them, ultimately enhancing the overall user experience.

---

## TYPE 4 – Benefits from Data
**Q:** What is the frequency of booking at the same place?
- **Justification:** It allows the data scientist to know the behavior of the user in order to improve the disposition of the booking spots and analyse data to propose data based solutions.

---

## TYPE 5 – Mixed Value
**Q:** In which locations do users open the app most frequently to look for an umbrella?.
- **Justification:** It allows people to decide where to set up new stations and to know where most pedestrians walk.

---


# VD Map
Link for a better visualization: [VD Map](https://lucid.app/lucidspark/f62938cb-8862-4735-8fb0-1a8c88de8079/edit?viewport_loc=-3194%2C-1772%2C6920%2C3912%2C0_0&invitationId=inv_b1d74040-06b9-400f-92a5-6c2314d208f9)

In the Map, climate data is represented by a dotted line, indicating that it is external data whose source, accessibility, and quality are still unknown.

<div style="width: 100%; height: 600px; overflow: auto; border: 1px solid #ccc;">
  <img src="https://github.com/user-attachments/assets/71f1404b-07c1-4072-8a58-ad408aa9a285" alt="Desarrollo ágil" />
</div>

