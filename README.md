# ChromaDrift - U3SXTWV: Navigating the Spectrum of Digital Expression

[![Build Status](https://github.com/chromadrift/chromadrift-u3sxtwv/actions/workflows/ci.yml/badge.svg)](https://github.com/chromadrift/chromadrift-u3sxtwv/actions/workflows/ci.yml)
[![Code Climate](https://codeclimate.com/github/chromadrift/chromadrift-u3sxtwv/badges/gpa.svg)](https://codeclimate.com/github/chromadrift/chromadrift-u3sxtwv)
[![Test Coverage](https://codeclimate.com/github/chromadrift/chromadrift-u3sxtwv/badges/coverage.svg)](https://codeclimate.com/github/chromadrift/chromadrift-u3sxtwv/coverage)
[![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-brightgreen.svg)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/rails-7.1.3-blue.svg)](https://rubyonrails.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Contributors](https://img.shields.io/github/contributors/chromadrift/chromadrift-u3sxtwv)](https://github.com/chromadrift/chromadrift-u3sxtwv/graphs/contributors)

Welcome to the official repository for **ChromaDrift - U3SXTWV**, a cutting-edge digital showcase and community platform designed specifically for artists, photographers, illustrators, and designers. ChromaDrift aims to be the premier destination where creativity flows freely, connections are forged, and digital art finds its true audience.

## About the Project

In an increasingly visual world, digital artists often struggle to find a dedicated space that truly highlights their unique vision, fosters meaningful connections, and provides tools for both creation and curation. Existing platforms can be fragmented, visually uninspiring, or lack the nuanced features essential for showcasing high-quality digital work.

**ChromaDrift - U3SXTWV** emerges as the solution. Built with Ruby on Rails, it offers a robust, scalable, and visually stunning environment for artists to:

*   **Showcase Masterpieces:** Upload and display high-resolution images, animations, and short-form videos with customizable layouts and robust metadata management.
*   **Connect & Collaborate:** Engage with a vibrant community of peers and enthusiasts through likes, comments, follows, and direct messaging. Discover new talent and potentially collaborate on projects.
*   **Curate & Discover:** Organize artworks into themed collections, explore trending content, and discover new artists through advanced search and AI-powered recommendation engines that understand artistic styles and palettes.
*   **Gain Visibility:** Leverage a platform optimized for discoverability, providing artists with analytics on their portfolio's performance and audience engagement.

Our vision for ChromaDrift is to empower artists by providing them with the tools and community they need to thrive in the digital landscape, transforming how digital art is shared, experienced, and valued.

### Project Origins and Philosophy

The alphanumeric suffix `U3SXTWV` isn't just a random string; it represents "Universal Creative Spectrum: eXplore, Transcend, Visualize." It's a reminder of our core philosophy: to create a universal platform where creativity knows no bounds, encouraging users to explore new horizons, transcend traditional artistic limits, and visualize their wildest dreams.

ChromaDrift is more than just a portfolio site; it's a dynamic ecosystem where every brushstroke, pixel, and filter tells a story. We believe in:
*   **Quality over Quantity:** Emphasizing high-fidelity display and presentation of art.
*   **Community-driven Growth:** Fostering a supportive and interactive environment.
*   **Innovation & Accessibility:** Continuously integrating new technologies to enhance user experience while keeping the platform intuitive and easy to use for everyone.

## Key Features

ChromaDrift is packed with features designed to enrich the digital art experience for both creators and enthusiasts.

### Core Functionality for Artists & Users

*   **Personalized Dashboards & User Profiles:** Fully customizable profiles to showcase an artist's brand, bio, and portfolio statistics.
*   **Advanced Portfolio Management:**
    *   **High-Resolution Media Uploads:** Support for various image formats (JPG, PNG, GIF, WebP), and short video formats, ensuring lossless quality.
    *   **Dynamic Collections:** Organize artworks into thematic collections, series, or projects for better narrative flow.
    *   **Metadata Richness:** Comprehensive fields for titles, descriptions, tags, tools used, dimensions, and licensing information.
    *   **Version Control for Artworks:** (Planned) Ability to track iterations of a digital piece.
*   **Interactive Community Features:**
    *   **Follow System:** Connect with favorite artists and keep up with their latest creations.
    *   **Likes & Comments:** Engage directly with artworks and provide constructive feedback.
    *   **Sharing & Embedding:** Easily share artworks across social media platforms or embed them on external websites.
    *   **Direct Messaging:** Private communication channel for artists and collaborators.
*   **Discovery & Curation Engines:**
    *   **Intelligent Search:** Powerful search capabilities by artist, title, tags, style, and color palette.
    *   **Trending & Editor's Picks:** Curated sections to highlight popular and exceptional artworks.
    *   **AI-Powered Recommendations:** Smart suggestions for artworks and artists based on user preferences and viewing history.
*   **Responsive & Intuitive UI/UX:** A beautiful and seamless experience across desktops, tablets, and mobile devices, ensuring your art looks stunning everywhere.

### Technical Highlights & Advanced Features

*   **Robust Backend with Ruby on Rails:** Leveraging the power and convention of Rails for rapid development, maintainability, and scalability.
*   **Efficient Media Handling with Active Storage & AWS S3:** Secure, scalable, and high-performance storage for all uploaded media assets, including intelligent image processing (resizing, optimizing) at the point of upload.
*   **Asynchronous Processing with Sidekiq & Redis:** Background job processing for resource-intensive tasks like media encoding, thumbnail generation, and complex analytics, ensuring a smooth user experience.
*   **Real-time Notifications with Action Cable:** Instant updates for new followers, comments, likes, and direct messages, fostering live interaction.
*   **Authentication & Authorization:** Secure user management with Devise and granular permissions with Pundit, ensuring data integrity and user privacy.
*   **Comprehensive API:** A well-documented RESTful API for potential future integrations and mobile applications.
*   **Optimized Performance:** Extensive caching strategies (Redis, page/fragment caching) and database optimizations (PostgreSQL) for blazing-fast load times.
*   **Full Test Coverage:** A robust suite of RSpec and Capybara tests ensures reliability and facilitates confident feature development.
*   **Modern Frontend Stack:** Utilizes HTML5, TailwindCSS for utility-first styling, and Stimulus.js for light-weight, performant JavaScript interactivity, complementing Rails' Hotwire approach.
*   **Search & Analytics:** Integrated search with Ransack or a more advanced solution (e.g., Elasticsearch, Algolia - future consideration), coupled with internal analytics for artists.

## Technologies Used

ChromaDrift is built upon a modern, robust, and scalable technology stack.

### Backend & Database
*   **Ruby:** `3.2.2`
*   **Ruby on Rails:** `7.1.3`
*   **Database:** PostgreSQL `16.x`
*   **Background Jobs:** Sidekiq `7.x` with Redis `6.x`
*   **Authentication:** Devise `4.x`
*   **Authorization:** Pundit `2.x`
*   **File Storage:** Active Storage `7.x` (backed by Amazon S3)
*   **Image Processing:** ImageMagick / MiniMagick (via Active Storage)
*   **Search:** Ransack `4.x`
*   **Real-time Features:** Action Cable `7.x`

### Frontend
*   **HTML5 & CSS3:** Semantic markup and modern styling.
*   **CSS Framework:** TailwindCSS `3.x`
*   **JavaScript:** Stimulus.js `3.x`
*   **Bundling:** esbuild (integrated with Rails)
*   **Icons:** Heroicons (via Tailwind)

### Development & DevOps
*   **Version Control:** Git
*   **Repository Hosting:** GitHub
*   **CI/CD:** GitHub Actions
*   **Testing Frameworks:** RSpec `6.x`, Capybara `3.x`, FactoryBot `6.x`, Faker `3.x`
*   **Code Quality:** RuboCop `1.x`
*   **Local Environment:** Docker/Docker Compose (recommended for consistency)
*   **Deployment Targets:** Heroku, AWS EC2, DigitalOcean Droplets (with Docker)

## Getting Started

Follow these instructions to get a local copy of ChromaDrift up and running on your development machine for testing and development purposes.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** `3.2.2` (we recommend using `rbenv` or `RVM` to manage Ruby versions)
*   **Rails:** `7.1.3`
*   **PostgreSQL:** `16.x` (or a compatible version)
*   **Node.js:** `18.x` or higher (required for `esbuild` and `yarn`)
*   **Yarn:** `1.22.x` or `npm` `9.x` (for JavaScript package management)
*   **Git:** Latest version
*   **Redis:** `6.x` or higher

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/chromadrift/chromadrift-u3sxtwv.git
    cd chromadrift-u3sxtwv
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install # or npm install
    ```

4.  **Database Setup:**
    ChromaDrift uses PostgreSQL. Ensure your PostgreSQL server is running.
    ```bash
    rails db:create
    rails db:migrate
    rails db:seed # Optional: seeds your database with some initial data for testing
    ```

5.  **Environment Variables:**
    ChromaDrift uses Rails' `credentials.yml.enc` for sensitive production keys and `.env` for local development configurations.

    *   **`config/credentials.yml.enc`:** For production and staging environments, ensure you have your `RAILS_MASTER_KEY` set.
        *   If you're contributing, you likely won't need to modify this unless adding new services.
        *   To view or edit credentials (for maintainers): `EDITOR="nano" rails credentials:edit`

    *   **`.env` for local development:** Create a `.env` file in the root of your project directory.
        ```
        # .env example
        RAILS_ENV=development
        SECRET_KEY_BASE=your_generated_secret_key_base_here # Generate with 'rails secret'
        DATABASE_URL=postgresql://localhost:5432/chromadrift_development
        REDIS_URL=redis://localhost:6379/1

        # AWS S3 for Active Storage (replace with your actual credentials if testing S3 locally)
        # ACTIVE_STORAGE_SERVICE=amazon
        # AWS_ACCESS_KEY_ID=your_aws_access_key_id
        # AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
        # AWS_REGION=your_aws_region_e.g._us-east-1
        # AWS_BUCKET_NAME=your_aws_bucket_name

        # Mailer Configuration (for Devise emails, etc.)
        # MAILER_DEFAULT_FROM_EMAIL=no-reply@chromadrift.com
        # MAILER_DELIVERY_METHOD=smtp
        # SMTP_ADDRESS=smtp.mailtrap.io
        # SMTP_PORT=2525
        # SMTP_DOMAIN=example.com
        # SMTP_USERNAME=your_mailtrap_username
        # SMTP_PASSWORD=your_mailtrap_password
        ```
        Remember to replace placeholder values with your actual configuration. You can generate a `SECRET_KEY_BASE` using `rails secret`. We recommend using a tool like `dotenv-rails` for loading `.env` variables if you prefer this method over `local.yml` for `figaro` or similar. For simplicity, Rails 7.x often relies on `config/local_env.yml` or direct ENV variables.

6.  **Start Background Workers:**
    ChromaDrift utilizes Sidekiq for background job processing. You'll need to start a Sidekiq worker process.
    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    Keep this terminal window open.

7.  **Run the Development Server:**
    In a new terminal window, start the Rails development server:
    ```bash
    rails s
    ```
    The application should now be accessible at `http://localhost:3000`.

### Running Tests

It's crucial to run tests to ensure everything is set up correctly and to verify that any changes you make don't introduce regressions.

1.  **Run all tests:**
    ```bash
    bundle exec rspec
    ```

2.  **Run specific test files:**
    ```bash
    bundle exec rspec spec/models/artwork_spec.rb
    ```

3.  **Run tests with coverage reports:**
    If you have SimpleCov enabled (configured in `spec_helper.rb`), running tests will generate a coverage report in the `coverage/` directory. Open `coverage/index.html` in your browser.

## Database Schema Overview

ChromaDrift's data model is designed to be flexible and extensible, focusing on artists, artworks, and their interactions.

### Key Models:

*   **`User`**: Core user authentication (via Devise), stores artist profiles, authentication details, etc.
*   **`Artwork`**: Represents a single piece of digital art. Contains title, description, tags, category, and attaches media via Active Storage.
*   **`Collection`**: Allows users to group `Artwork`s into curated sets or series.
*   **`Comment`**: User-generated feedback on artworks.
*   **`Like`**: Records user appreciation for artworks or comments.
*   **`Follow`**: Connects users, enabling artists to build an audience and users to track artists.
*   **`Tag`**: Categorizes artworks (many-to-many relationship with `Artwork`).
*   **`Category`**: Broad classification for artworks (e.g., "Photography", "Digital Painting").
*   **`Notification`**: Stores real-time notifications for users.

For a detailed view of the database schema, please refer to the `db/schema.rb` file or generate a visual ERD (Entity-Relationship Diagram) using tools like `rails-erd`.

## Deployment

ChromaDrift is designed for standard Rails deployment practices.
While this README focuses on local development, here are some high-level considerations for production deployment:

*   **Environment Variables:** Ensure all production-specific environment variables (`SECRET_KEY_BASE`, `DATABASE_URL`, `REDIS_URL`, AWS credentials, mailer settings, etc.) are securely configured for your hosting environment.
*   **Asset Precompilation:** Run `rails assets:precompile` during your build process.
*   **Web Server:** Use a production-ready web server like Puma or Unicorn.
*   **Background Jobs:** Ensure Sidekiq is running as a separate process and monitored.
*   **Database:** Use a managed PostgreSQL service for reliability and scalability.
*   **File Storage:** Active Storage should be configured to use a cloud provider like AWS S3.
*   **CI/CD:** Utilize GitHub Actions (as configured in `.github/workflows/ci.yml`) or similar tools for automated testing and deployment.

Common deployment platforms include Heroku, AWS Elastic Beanstalk, DigitalOcean App Platform, or custom Docker deployments on cloud VMs.

## Contributing

We wholeheartedly welcome contributions to ChromaDrift - U3SXTWV! Whether you're fixing bugs, adding new features, improving documentation, or refining the UI, your help is invaluable.

Please take a moment to review our contribution guidelines to ensure a smooth and effective collaboration.

### How to Contribute

1.  **Fork the repository:** Start by forking `chromadrift/chromadrift-u3sxtwv` to your GitHub account.
2.  **Clone your fork:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/chromadrift-u3sxtwv.git
    cd chromadrift-u3sxtwv
    ```
3.  **Create a new branch:** Choose a descriptive name for your branch (e.g., `feature/add-dark-mode`, `bugfix/profile-image-upload`).
    ```bash
    git checkout -b feature/your-awesome-feature
    ```
4.  **Make your changes:** Implement your feature or fix the bug.
    *   **Follow Code Style:** Adhere to our RuboCop configurations (`.rubocop.yml`). Run `bundle exec rubocop -a` to auto-correct most issues.
    *   **Write Tests:** All new features and bug fixes should be accompanied by appropriate tests (RSpec, Capybara).
    *   **Update Documentation:** If your changes affect user-facing features or installation, update the relevant documentation.
5.  **Run Tests:** Before committing, ensure all tests pass.
    ```bash
    bundle exec rspec
    ```
6.  **Commit your changes:** Write clear, concise commit messages. We encourage Conventional Commits (e.g., `feat: Add user avatar uploads`, `fix: Correct broken image links`).
    ```bash
    git commit -m "feat: Briefly describe your feature or fix"
    ```
7.  **Push to your fork:**
    ```bash
    git push origin feature/your-awesome-feature
    ```
8.  **Create a Pull Request:** Go to the original `chromadrift/chromadrift-u3sxtwv` repository on GitHub and open a new Pull Request from your feature branch.
    *   **Provide a clear description:** Explain your changes, why they are necessary, and any potential impacts.
    *   **Reference issues:** If your PR addresses an existing issue, link it (e.g., `Closes #123`).
    *   **Screenshot/GIFs:** For UI changes, include screenshots or GIFs to demonstrate the new functionality.

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, please review and adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). We expect all contributors to uphold these standards.

### Reporting Bugs and Suggesting Features

*   **Bugs:** If you find a bug, please open an issue on GitHub. Provide a clear, detailed description of the problem, steps to reproduce it, expected behavior, and your environment (OS, browser, Ruby/Rails versions).
*   **Feature Requests:** We'd love to hear your ideas! Open an issue to suggest new features or improvements. Describe the problem your feature solves and how you envision it working.

## Future Enhancements & Roadmap

ChromaDrift is a living project with ambitious goals. Here are some areas we plan to explore and develop:

*   **Integrated Marketplace:** Allow artists to sell digital prints, licenses, or commissions directly through the platform.
*   **Advanced Analytics Dashboard:** Provide artists with detailed insights into their portfolio's performance, audience demographics, and engagement.
*   **Collaborative Project Spaces:** Tools for multiple artists to work on shared projects privately.
*   **Live Streaming & Workshops:** Integrate features for artists to stream their creative process or host workshops.
*   **AR/VR Integration:** Explore ways to showcase digital art in augmented or virtual reality environments.
*   **Mobile Applications:** Native iOS and Android apps to extend the ChromaDrift experience.
*   **Enhanced AI for Content Curation:** Deeper AI models for style recognition, mood analysis, and personalized content feeds.

We are excited about these possibilities and encourage community input on prioritizing future development.

## License

ChromaDrift - U3SXTWV is open-source software licensed under the [MIT License](LICENSE.md).

## Contact

For general inquiries, support, or to connect with the ChromaDrift team:

*   **Email:** `contact@chromadrift.com`
*   **GitHub Issues:** [https://github.com/chromadrift/chromadrift-u3sxtwv/issues](https://github.com/chromadrift/chromadrift-u3sxtwv/issues)

We look forward to building a vibrant and inspiring community with you!

## Acknowledgments

We extend our sincere gratitude to:

*   The entire Ruby on Rails core team and community for creating such an incredible framework.
*   All the developers behind the open-source libraries and tools that make ChromaDrift possible (Devise, Sidekiq, PostgreSQL, TailwindCSS, etc.).
*   Our early contributors and testers for their invaluable feedback and support.
*   The broader digital art community for inspiring us to build this platform.