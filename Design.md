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

The design language that is targeted is modern that is a little minimalist. To fasten and ease the development, some parts are made with pre-ready components, like from ShadCN. Everything needs to scale on mobile and on desktop screens, even on ones with larger PPI.

## Landing Page

![landing_page](https://github.com/user-attachments/assets/a7fa1398-8cda-4770-98fb-26c51a6b81e2)

## Login and register

![login](https://github.com/user-attachments/assets/f200e7f7-8c83-4738-8a26-b55fd7f8d217)

![register](https://github.com/user-attachments/assets/3bc37244-e723-4807-bf40-b436d49102db)

## Dashboard

## Flash cards front page



## Flash cards play and finish

## Settings

![settings](https://github.com/user-attachments/assets/6fee5b57-3c70-4f32-883c-64aca21a7fd4)


