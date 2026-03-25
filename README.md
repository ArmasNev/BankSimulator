# Bank Queue Simulator

A JavaFX-based desktop application for simulating and analyzing queue management in a banking environment. Users can experiment with different operational parameters to study queue dynamics, waiting times, and service efficiency.

## Overview

BankSimulator is an interactive discrete event simulation tool designed to model how banks handle customer service queues.

### Key Capabilities

- **Dynamic Parameter Control** - Adjust simulation settings in real-time
- **Multiple Clerks (Queues)** - Simulate multiple service points
- **Configurable Service Times** - Set how long each clerk takes to serve customers
- **Adjustable Arrival Rates** - Control how frequently new customers enter the bank
- **Real-time Statistics** - Monitor queue metrics and performance indicators
- **Comprehensive Testing** - JUnit and GUI tests ensure simulation accuracy

## Features

### Simulation Parameters

1. **Number of Clerks (Service Points)**
   - Configure how many service queues the bank operates
   - Observe impact on overall service efficiency

2. **Service Time Per Client**
   - Set the duration clerks take to serve each customer
   - Test different service speeds and their effects on queues

3. **Customer Arrival Frequency**
   - Control how often new customers arrive at the bank
   - Simulate busy periods and quiet times

### Visualization & Analysis

- Real-time queue visualization
- Performance metrics and statistics
- Queue length monitoring
- Average waiting times
- Service utilization rates

## Technologies Used

### Core Framework
- **Java 17** - Primary programming language
- **JavaFX 20.0.1** - Desktop GUI framework
  - javafx-graphics
  - javafx-fxml
  - javafx-controls

### Build & Dependency Management
- **Apache Maven 3.9.6** - Project automation and build management

### Testing & Quality Assurance
- **JUnit 5 (Jupiter)** - Unit testing framework
- **Mockito 5.3.1** - Mock object framework for testing

### Data (Optional)
- **MariaDB 3.1.2** - Database for storing simulation results
- **MariaDB JDBC Driver** - Database connectivity

### Development
- **IntelliJ IDEA**
