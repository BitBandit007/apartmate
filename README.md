# Apartment Management System (Desktop)

A Java Swing desktop app for managing an apartment building, backed by a MySQL database.

## Features

- Add renters with contact, nominee and flat details
- Search, view and remove renters
- Look up bills by unit and record payments
- Log complaints for a unit

## Built with

Java (Swing, JDBC), MySQL, NetBeans

## Run it

1. Create a MySQL database called `apartment_system` and import `database.sql`.
2. Set your database login in the `APARTMATE_DB_USER` and `APARTMATE_DB_PASSWORD` environment variables.
3. Open `Building management System` in NetBeans, add [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) to the libraries, and run it.

This is a course project: the app's own login is a fixed demo account, `admin` / `admin`. For my work on secure authentication, see [Aegis](https://github.com/BitBandit007/Aegis-Secure-Portal).

## Team

Md. Mohaimin Mahin, Nur Azad Turzo, Mohammad Anisur Rahman, Tahmid Hasan Siam and Dipu Ahmed. Advanced Programming Lab (CSE 342), BUBT.
