# Architecture

Our application uses an architecture that relies on Next.js for both frontend and backend development. Supabase is used for authentication and database services, and the OpenAI API provides AI functionalities.

```
+------------+                +-----------------+
|   Client   |  <---------->  |     Next.js     |
| (Browser)  |                |   Front-End     |
+------------+                +-----------------+
                                      ^
                                      |
                                      v
                       +-------------------------+            +----------+
                       |     Next.js Backend     | <------>   | Supabase |
                       |  (Server-Side + API)    |            | (DB/Auth)|
                       +-------------------------+            +----------+
                                     ^
                                     |
                                     v
                       +-------------------------+
                       |       OpenAI API        |
                       |        (External)       |
                       +-------------------------+

```



# Database

Provided by Supabase, based on PostgreSQL. Supabase provides an ORM for the codebase, which eases the development and makes it safer, since the developer doesn't need to write raw SQL-queries.

# User interface

The design language that is targeted is modern and a little minimalist. To fasten and ease the development, some parts are made with pre-ready components, like from ShadCN. Everything needs to scale on mobile and on desktop screens, even on ones with larger PPI.

## Landing Page

![landing_page](https://github.com/user-attachments/assets/a7fa1398-8cda-4770-98fb-26c51a6b81e2)


## Register

![register](https://github.com/user-attachments/assets/3bc37244-e723-4807-bf40-b436d49102db)

## Login

![login](https://github.com/user-attachments/assets/f200e7f7-8c83-4738-8a26-b55fd7f8d217)

## Dashboard

![dashboard](https://github.com/user-attachments/assets/575b2230-f1a5-42a7-a31d-9b7e17eb421f)

## Flashcards

![flashcards](https://github.com/user-attachments/assets/b34b0574-8ff2-497e-ae5e-80efe4254ac3)

## Study Chat

![study_chat](https://github.com/user-attachments/assets/61a5f34b-2b06-4f4d-8f5c-a85ff8987eb1)

## Settings

![settings](https://github.com/user-attachments/assets/6fee5b57-3c70-4f32-883c-64aca21a7fd4)


