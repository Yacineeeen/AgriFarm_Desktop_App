<div align="center">

# AgriFarm Desktop — JavaFX Farm Management App

Java desktop application for managing a farm: crops and studies, livestock, sales, machinery, users, and subscriptions with billing. It shares its domain with the [AgriFarm web platform](https://github.com/Yacineeeen/AgriFarm_Website).

<img src="https://img.shields.io/badge/ESPRIT-Team_project-14B8A6?style=flat-square" alt="ESPRIT · Team project"> <img src="https://img.shields.io/badge/Java-0B2233?style=flat-square&logo=openjdk&logoColor=5EEAD4" alt="Java"> <img src="https://img.shields.io/badge/JavaFX-0B2233?style=flat-square" alt="JavaFX"> <img src="https://img.shields.io/badge/MySQL-0B2233?style=flat-square&logo=mysql&logoColor=5EEAD4" alt="MySQL"> <img src="https://img.shields.io/badge/Maven-0B2233?style=flat-square&logo=apachemaven&logoColor=5EEAD4" alt="Maven"> <img src="https://img.shields.io/badge/Stripe-0B2233?style=flat-square&logo=stripe&logoColor=5EEAD4" alt="Stripe">

[Demo](#-demo) · [My part](#my-part-crop-studies) · [Modules](#modules) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally)

</div>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## 🎬 Demo

<table>
<tr><td><img src="https://github.com/user-attachments/assets/269901ca-c252-4e5f-bd8e-f808afaa1886" width="100%" alt="Dashboard"></td><td><img src="https://github.com/user-attachments/assets/b2f4e7e9-1056-4185-b969-e6e20a88bb9d" width="100%" alt="Screen 2"></td></tr>
<tr><td><img src="https://github.com/user-attachments/assets/d0b68440-fab2-439c-9004-1f9c9bd8631c" width="100%" alt="Screen 3"></td><td><img src="https://github.com/user-attachments/assets/00811ae4-d5ce-4c9a-95b1-0b66f113ad7d" width="100%" alt="Screen 4"></td></tr>
</table>

ESPRIT team project.

## My part: crop studies

I built the studies module (*gestion des études*), for both administrators and farmers.

- Create, edit and delete studies that link a crop to an expert
- Email the expert when a study is assigned
- Search, sorting and an animated card view
- Statistics by climate and soil type, and PDF export

## Modules

- **Crops & studies** — register crops and run studies with expert-assigned attributes
- **Sales** — products, cart, orders and Stripe test payments
- **Livestock** — animal records and statistics
- **Users** — accounts, login, password reset by emailed code
- **Machinery** — equipment and maintenance with technicians
- **Subscriptions & billing** — plans and invoices

Also included: email notifications (JavaMail), calendar, charts (JFreeChart), PDF export (iText), interactive map (JXMapViewer2).

## Tech stack

Java · JavaFX (FXML, JFoenix, ControlsFX) · MySQL (JDBC) · Maven · Stripe Java · JavaMail · JFreeChart · iText · JUnit 5

## Run it locally

```bash
# 1. Create the MySQL database and set the connection in the project's database utility class
# 2. Build and run
mvn clean javafx:run
```

The main class is `tools.MainFX`. The database script is not included in this repository.

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

<div align="center">

**Mohamed Yassine Abidi** — Data Science & AI Engineering student at ESPRIT

<a href="https://github.com/Yacineeeen"><img src="https://img.shields.io/badge/More_projects-0B2233?style=for-the-badge&logo=github&logoColor=5EEAD4" alt="More projects"></a>
<a href="https://www.linkedin.com/in/mohamed-yassine-abidi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

</div>
