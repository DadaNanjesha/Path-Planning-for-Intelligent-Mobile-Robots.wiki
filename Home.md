
# 📖 **Path Planning for Intelligent Mobile Robots - Wiki**

Welcome to the official Wiki for the **Path-Planning-for-Intelligent-Mobile-Robots** project! This page provides detailed documentation, usage instructions, and additional resources to help you get the most out of this repository.

---

## 🚀 **Overview**

This repository focuses on **path planning algorithms** for intelligent mobile robots. It includes implementations of popular algorithms such as **A*, Bidirectional A*, D*, RRT*, Theta*, and DQN-A***. These algorithms are designed to help robots navigate efficiently in various environments, from structured static settings to dynamic and high-dimensional spaces.

---

## 📂 **Repository Structure**

Here’s a quick overview of the repository structure:

```
📦 Path-Planning-for-Intelligent-Mobile-Robots
├── 📂 A_Star
│   ├── 📄 README.md
│   ├── 📄 a_star_algorithm.py
│   ├── 📄 a_star_bidirectional_algorithm.py
├── 📂 D_Star
│   ├── 📄 README.md
│   ├── 📄 d_star.py
├── 📂 Hybrid_DQN_A_Star
│   ├── 📄 README.md
│   ├── 📄 hybrid_dqn_a_star_algorithm.py
├── 📂 RRT_Star
│   ├── 📄 README.md
│   ├── 📄 rrt_star_algorithm.py
├── 📂 Theta_Star
│   ├── 📄 README.md
│   ├── 📄 theta_star_algorithm.py
├── 📂 media
│   ├── 📹 astar.gif
│   ├── 📹 astar_bidirectional.gif
│   ├── 📹 dstar.gif
│   ├── 📹 dqn_astar.gif
│   ├── 📹 rrtstar.gif
│   ├── 📹 thetastar.gif
├── 📂 test
│   ├── 📄 test_astar.py
│   ├── 📄 test_dstar.py
│   ├── 📄 test_hybrid_dqn_a_star.py
│   ├── 📄 test_rrt_star.py
│   ├── 📄 test_theta_star.py
├── 📄 .gitignore
├── 📄 LICENSE
├── 📄 README.md
├── 📄 requirements.txt
├── 📄 setup.py
├── 📄 CITATION.cff
```

---

## 🛠️ **Getting Started**

### **Prerequisites**
Before using this repository, ensure you have the following installed:
- Python 3.8 or higher
- Required Python libraries (listed in `requirements.txt`)

### **Installation**
1. Clone the repository:
   ```bash
   git clone https://github.com/DadaNanjesha/Path-Planning-for-Intelligent-Mobile-Robots.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Path-Planning-for-Intelligent-Mobile-Robots
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

---

## 🧠 **Algorithms Overview**

### **1. A* Algorithm**
- **Description**: A heuristic-based search algorithm for finding the shortest path in structured environments.
- **Best Use Case**: Warehouse automation, grid-based navigation.

### **2. Bidirectional A***
- **Description**: A variant of A* that searches from both the start and goal simultaneously.
- **Best Use Case**: Dynamic environments with known obstacles.

### **3. D* Algorithm**
- **Description**: A dynamic path planning algorithm for real-time replanning.
- **Best Use Case**: Semi-dynamic environments with changing obstacles.

### **4. RRT* (Rapidly-exploring Random Tree)**
- **Description**: A sampling-based algorithm for high-dimensional spaces.
- **Best Use Case**: Exploration and high-dimensional navigation.

### **5. Theta* Algorithm**
- **Description**: An any-angle path planning algorithm for smooth trajectories.
- **Best Use Case**: Precise trajectory planning and smooth motion.

### **6. DQN-A* (Deep Q-Network with A*)**
- **Description**: A hybrid algorithm combining deep reinforcement learning with A*.
- **Best Use Case**: AI-enhanced real-time obstacle avoidance.

---

## 📊 **Performance Metrics**

| **Algorithm**         | **Execution Time (s)** | **Path Length** | **Steps Taken** | **Direction Changes** | **Optimality**       | **Computational Efficiency** | **Scalability** | **Adaptability to Dynamic Environments** |
|------------------------|------------------------|-----------------|-----------------|-----------------------|----------------------|------------------------------|-----------------|------------------------------------------|
| **A***                | 20.45 - 30.48          | 85.05           | 67              | 13                    | High                 | Low                          | Low             | Low                                      |
| **Bidirectional A***  | 4.20 - 5.46            | 96.77           | 87              | 7                     | Moderate             | High                         | Moderate        | High                                     |
| **D***                | 20.50 - 22.11          | 85.05           | 67              | 13                    | High                 | Low                          | Low             | Moderate                                 |
| **RRT***              | 8.03 - 39.19           | 104.69 - 113.35 | 22 - 24         | 21 - 22               | Low - Moderate       | Moderate                     | High            | High                                     |
| **Theta***            | 0.08 - 0.12            | 82.27           | 6               | 4                     | Very High            | Very High                    | High            | Low                                      |
| **DQN-A***            | 0.01                   | 85.05           | 67              | 13                    | High                 | Very High                    | Very High       | Very High                                |

---

## 📚 **How to Cite This Project**

If you use this project in your research or work, please cite it using the citation information provided in the `CITATION.cff` file. You can find the citation by clicking the **"Cite this repository"** button on the GitHub page or by downloading the `CITATION.cff` file.

---

## 🌟 **Contributing**

We welcome contributions to this project! If you'd like to contribute, please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed description of your changes.

---

## 📧 **Contact**

For questions, feedback, or collaboration opportunities, feel free to reach out:  
- **Author**: [Dada Nanjesha Gouda Shanbog](https://dada-nanjesha.github.io)
- **GitHub Profile**: [DadaNanjesha](https://github.com/DadaNanjesha)  

---

## 🔗 **Additional Resources**
- [Project Wiki](https://github.com/DadaNanjesha/Path-Planning-for-Intelligent-Mobile-Robots/wiki)  
- [Zenodo Archive](https://doi.org/10.5281/zenodo.14954658)  
- [Author's Website](https://dada-nanjesha.github.io)  

---

This Wiki page is designed to be **informative, visually appealing, and easy to navigate**. It provides all the necessary details for users to understand, use, and contribute to your project. Let me know if you need further refinements! 🚀