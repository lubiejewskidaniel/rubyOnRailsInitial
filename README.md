# Ruby on Rails Hello World App

## Project Description

This is a simple "Hello World" web application built using Ruby on Rails.  
The purpose of this project was to create a minimal Rails application that runs locally and displays a basic page in the browser.

The application uses a `HomeController` with an `index` action and a corresponding view that renders a simple message.

## Running the Application

To run the application locally:

1. Clone the repository

```bash
git clone <repository-url>
```

2. Navigate to the project folder

```bash
cd HelloWorld_app
```

3. Install dependencies

```bash
bundle install
```

4. Start the Rails server

```bash
rails server
```

5. Open your browser and go to:

```
http://localhost:3000
```

You should see the **Hello World** page.

## Notes / Learning Experience

This project was my first experience working with Ruby and Ruby on Rails. While building it, I encountered an issue where the `index` page was not displayed on the root route (`localhost:3000`). After reviewing the Rails documentation, I learned that the root route needs to be explicitly defined in `config/routes.rb`.

Adding the following line resolved the issue:

```ruby
root "home#index"
```

This change ensures that visiting the root path loads the `index` action from the `HomeController`.

Although Ruby on Rails was new to me, I noticed several similarities to patterns I have used before, especially the MVC architecture. At the same time, the structure of Rails feels very intuitive.

My previous main stack has been **JavaScript with React and Next.js**, but I am open to learning new technologies and expanding my backend experience.

This task was a great introduction to Rails and I am looking forward to learning more.
