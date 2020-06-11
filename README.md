# FlipperGate

A system for controlling merchant feature access, processing account data, and managing API consistency for various platform services.

FlipperGate acts as a middleware and management system designed to control the flow of merchant features, ensure consistent API handling across different services, and facilitate complex account and activity data processing within a multi-platform environment.

## 💡 Features

*   **Feature Gating:** Control access and availability of specific merchant features based on predefined criteria.
*   **Account Data Processing:** Handle the flow and management of sensitive account data for various service providers.
*   **API Consistency Management:** Ensure consistency and reliability across various platform APIs.
*   **Merchant Control:** Provide mechanisms for controlling settings, updates, and interactions with merchant provider details.
*   **Automated Job Processing:** Implement job processing workflows (e.g., fetching activities, calculating balances).
*   **API Spec & Testing:** Maintain detailed specifications and rigorous tests for the API interactions and gating logic.

## 🚀 Setup

Instructions for setting up and configuring the FlipperGate environment are detailed in `gemfile_setup.rb`.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/josephsmith682/FlipperGate.git
    cd FlipperGate
    ```

2.  **Install Dependencies:**
    Run the setup script to install necessary gems and configure the environment:
    ```bash
    ./gemfile_setup.rb
    ```

## 📂 Repository Structure Highlights

This repository is structured around core functionalities, API specification, account processing logic, and testing:

*   **Core Logic (`src/core`):** Contains core services like `backoff_policy`, budget helpers, setup methods, and type group definitions for managing gating rules and operational policies.
*   **API Services (`src/api`):** Defines and includes specifications and logic for interaction with merchant-facing APIs and system API validation.
*   **Merchant Controllers & Providers (`src/merchants`):** Manages the interaction interfaces for merchant specific features and system providers.
*   **Utilities & Jobs (`src/utils`):** Implements jobs responsible for fetching external activities (SnapTrade), calculating balances, and other specific data processing tasks.
*   **Testing Suite (`src/tests`):** Provides a comprehensive suite of unit and specification tests (`flipper_spec.rb`, `flipper_gates_spec.rb`, `flipper_adapters_spec.rb`, and service specific tests) to ensure the correctness of feature gating, data handling, and API consistency checks.
*   **Interface Forms (`category_selection.html`, `settings_form.html.erb`):** Provides structured front-end/configuration resources related to merchant settings and feature selections.