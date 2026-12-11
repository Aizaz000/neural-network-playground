# Neural Network Playground

Neural Playground is an interactive, browser-based simulator that allows you to build, train, and visualize a simple artificial intelligence model directly on your computer. An artificial neural network is a computing system inspired by the human brain that learns to recognize patterns by adjusting internal numerical connections through repeated practice. This project is contained entirely within a single web page file, which means it requires no complex software installations, build tools, or active internet connection once you have downloaded it.

## Getting Started

Because this application runs directly inside any modern web browser, setting it up on your computer takes only a few moments. You can download the project from GitHub using either the standard web download method or the command-line tool called Git.

### Downloading Without Technical Tools

1. Navigate to the main page of this project repository on GitHub in your web browser.
2. Click the green button labeled **Code** near the top right of the file list.
3. Select **Download ZIP** from the dropdown menu to save a compressed folder of the project to your computer.
4. Locate the downloaded ZIP file on your computer and extract its contents into a regular folder.

### Downloading With Git

If you have Git, a version control tool for downloading and tracking code, installed on your computer, you can open your terminal or command prompt and run the following command to download a copy of the project:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

Replace the placeholder link above with the actual web address of the GitHub repository.

### Running the Application Locally

Once the project files are on your computer, open the project folder and double-click the `index.html` file. Your default web browser, such as Chrome, Firefox, Edge, or Safari, will open the file and launch the simulator immediately. You do not need to run a local web server or install any additional packages.

## Core Concepts Explained

Before exploring the controls, it helps to understand a few foundational ideas that appear throughout the interface.

* **Training and Testing Data:** To teach a network, you give it a collection of example points, known as training data, so it can learn the underlying pattern. You also set aside a separate group of examples, known as test data, to check whether the network can accurately predict answers for points it has never seen before.
* **Epoch:** An epoch represents one complete pass through the entire set of training examples. Watching the epoch counter rise shows how many full rounds of practice the network has completed.
* **Loss:** Loss is a numerical score that measures how wrong the network's predictions are compared to the actual answers. A lower loss value means the network is making more accurate predictions.
* **Weights and Biases:** Inside the network, every connection between two nodes carries a number called a weight, which determines how strongly one node influences the next. Each node also has a bias, which is a baseline number that shifts its output up or down. Learning happens as the network automatically adjusts these weights and biases to reduce its loss.

## Using the Simulator

The interface is divided into four main areas: the top control bar, the data panel on the left, the interactive network diagram in the center, and the output panel on the right.

### Top Control Bar

The top bar manages the training process and adjusts the mathematical rules that govern how the network learns.

* **Playback Controls:** Use the circular reset button to clear all learned weights and return the epoch counter to zero. Click the central play button to start or pause continuous training, or click the step button on the right to advance training by exactly one epoch at a time.
* **Max Epochs:** This dropdown menu lets you set an automatic stopping point for training, ranging from 100 to 2,000 epochs, or leave it set to Unlimited for continuous training.
* **Learning Rate:** This setting controls how big of an adjustment the network makes to its weights after each mistake. A smaller learning rate leads to slow, steady progress, while a larger rate learns faster but may overshoot the best solution.
* **Activation Function:** An activation function is a mathematical rule applied inside each neuron that decides how strongly it should fire, allowing the network to learn curved or complex patterns instead of just straight lines. You can choose between Tanh, ReLU, Sigmoid, and Linear.
* **Regularization and Regularization Rate:** Sometimes a network memorizes the exact training examples instead of learning the general pattern, a problem known as overfitting. Regularization adds a small penalty to large weights to keep the network simple and general. You can select None, L1, or L2 regularization and control the strength of that penalty using the Regularization Rate dropdown.
* **Problem Type:** You can switch between two fundamental machine learning tasks. Classification teaches the network to sort data points into distinct categories (such as blue versus orange), while Regression teaches the network to predict a continuous numerical value across a smooth surface.

### Left Panel: Data Configuration

The left panel controls the example dataset that the network attempts to learn.

* **Dataset Selection:** Click any of the four thumbnail cards to choose a pattern. In Classification mode, you can choose between Circle, XOR, Gaussian, and Spiral. In Regression mode, you can choose between Plane, Multi-Gauss, Wave, and Ripple.
* **Train / Test Split:** Drag this slider to decide what percentage of the generated points are used for training versus testing, ranging from 10% to 90%.
* **Noise:** Dragging the noise slider adds random scatter to the data points, making the underlying pattern messier and more realistic to learn.
* **Batch Size:** Instead of waiting to see every single training point before updating its weights, the network updates after looking at a small group of points called a batch. This slider adjusts the batch size from 1 to 30 points.
* **Regenerate Data:** Click this button at any time to generate a brand-new random sample of points using your current settings.

### Center Panel: Interactive Network Architecture

The center panel lets you design the structure of your neural network and inspect its internal behavior in real time.

* **Input Features:** Features are the mathematical properties of each point's coordinates ($X_1$ and $X_2$) that are fed into the network. You can choose from seven available features: $X_1$, $X_2$, $X_1^2$, $X_2^2$, $X_1 X_2$, $\sin(X_1)$, and $\sin(X_2)$. Click any feature box directly to turn it on or off, or use the plus and minus buttons at the top left of the panel to add or remove features.
* **Hidden Layers:** Hidden layers sit between the inputs and the final output, allowing the network to combine simple features into more complex shapes. Use the plus and minus buttons at the top right of the panel to add or remove hidden layers, supporting anywhere from zero to six hidden layers.
* **Neurons per Layer:** Each hidden layer column has its own plus and minus buttons at the top, allowing you to adjust the number of neurons in that layer from one to eight.
* **Inspecting Neurons and Weights:** Every hidden neuron displays a small live preview of the specific pattern it has learned. Hovering your mouse over any hidden neuron temporarily projects its pattern onto the large output plot on the right and displays its current bias value. The curved lines connecting the layers represent weights, where blue lines indicate positive values, orange lines indicate negative values, and thicker lines indicate stronger connections. Hovering over any line reveals its exact numerical weight.

### Right Panel: Output and Performance

The right panel visualizes how well the network is performing and what its final predictions look like.

* **Loss Metrics and Chart:** At the top of the panel, you can read the exact numerical Test Loss and Train Loss values. Directly beneath them, a live line graph plots both losses over time so you can see whether the network is steadily improving or beginning to overfit.
* **Output Heatmap:** The main square plot displays the network's predictions across the entire coordinate space, using a color gradient from orange ($-1$) through light gray ($0$) to blue ($+1$). The circular dots overlaid on the map represent your data points, where training points have a white outline and test points have a dark outline.
* **Display Toggles:** Use the **Show test data** checkbox to hide or reveal the test points on the output plot. When working in Classification mode, you can also check **Discretize output** to replace the smooth color gradient with solid, sharp color regions that clearly highlight the decision boundary.
