# AgriFarm Desktop — JavaFX Farm Management App

Java desktop application for managing a farm: crops and studies, livestock, sales, machinery, users, and subscriptions with billing. It shares its domain with the [AgriFarm web platform](https://github.com/Yacineeeen/AgriFarm_Website).

> ESPRIT team project. ✏️ **To fill in:** the year, your role and the modules you built.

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

> ✏️ **To fill in:** the database script and the exact main class if `javafx:run` isn't configured.

## Screenshots

![Dashboard](https://github.com/user-attachments/assets/269901ca-c252-4e5f-bd8e-f808afaa1886)
![Screen 2](https://github.com/user-attachments/assets/b2f4e7e9-1056-4185-b969-e6e20a88bb9d)
![Screen 3](https://github.com/user-attachments/assets/d0b68440-fab2-439c-9004-1f9c9bd8631c)
![Screen 4](https://github.com/user-attachments/assets/00811ae4-d5ce-4c9a-95b1-0b66f113ad7d)

## Author

**Mohamed Yassine Abidi** — [GitHub](https://github.com/Yacineeeen) · [LinkedIn](https://www.linkedin.com/in/mohamed-yassine-abidi/)
