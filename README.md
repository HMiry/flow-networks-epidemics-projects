# Network Dynamics Projects

A collection of computational projects exploring network dynamics, flow optimization, epidemic modeling, and traffic network analysis.

## 📁 Project Structure

```
├── Project 1/           # Flow Networks & Traffic Optimization
├── Project 2/           # Epidemic Modeling & Network Dynamics  
├── Project 3/           # Advanced Network Modeling
└── README.md           # This file
```

## 🔬 Project 1: Flow Networks & Traffic Optimization

**Focus**: Network flow theory, max-flow min-cut algorithms, and traffic optimization

### Key Topics Covered:
- **Max-Flow Min-Cut Theorem**: Finding minimum capacity cuts to disconnect networks
- **Flow Network Optimization**: Maximizing throughput with capacity constraints
- **Traffic Network Analysis**: Real-world highway network modeling using Los Angeles data
- **Social vs Individual Optimization**: Wardrop equilibrium vs system optimum
- **Toll Systems**: Using pricing to achieve optimal traffic distribution

### Main Exercises:
1. **Minimum Cut Analysis**: Calculate minimum capacity needed to disconnect source from sink
2. **Capacity Allocation**: Optimize extra capacity distribution to maximize throughput
3. **New Link Addition**: Strategic placement of new edges to improve network performance
4. **Perfect Matching**: Bipartite graph matching problems using max-flow algorithms
5. **Traffic Equilibrium**: Compare selfish routing vs system optimum behavior

### Technical Implementation:
- **Libraries**: NetworkX, CVXPY, NumPy, SciPy
- **Algorithms**: Ford-Fulkerson, minimum cut, convex optimization
- **Data**: Real traffic network data (node-link incidence matrix, capacities, travel times)

### Files:
- `2024.ipynb`: Complete Jupyter notebook with all implementations
- `Report.pdf`: Detailed mathematical analysis and results
- `*.mat`: MATLAB data files (traffic, capacities, flow, travel time)

---

## 🦠 Project 2: Epidemic Modeling & Network Dynamics

**Focus**: SIR epidemic models, random walks, and consensus dynamics on networks

### Key Topics Covered:
- **Continuous-Time Markov Chains**: Random walk processes on networks
- **Return Time Analysis**: Theoretical vs simulated hitting times
- **French-DeGroot Consensus**: Opinion dynamics and convergence conditions
- **Consensus Variance**: Statistical analysis of consensus formation
- **Graph Connectivity**: Impact of network structure on dynamics

### Main Exercises:
1. **Random Walk Simulation**: Particle movement with Poisson processes
2. **Return Time Calculation**: Theoretical vs empirical return times
3. **Consensus Dynamics**: Opinion formation under different network conditions
4. **Variance Analysis**: Statistical properties of consensus values
5. **Network Modification**: Effects of edge removal on dynamics

### Technical Implementation:
- **Libraries**: NetworkX, NumPy, Matplotlib
- **Algorithms**: Eigenvalue decomposition, iterative methods
- **Simulation**: Monte Carlo methods, Poisson processes

### Files:
- `HW2.ipynb`: Complete implementation and analysis
- `HW2.pdf`: Detailed report with mathematical derivations

---

## 📊 Project 3: Advanced Network Modeling

**Focus**: Preferential attachment, epidemic spread, and parameter estimation

### Key Topics Covered:
- **Preferential Attachment**: Barabási-Albert model implementation
- **SIR Epidemic Models**: Disease spread on complex networks
- **Vaccination Strategies**: Impact of vaccination on epidemic dynamics
- **Parameter Estimation**: Fitting models to real pandemic data (H1N1 Sweden 2009)
- **Network Comparison**: Regular vs scale-free network behavior

### Main Exercises:
1. **Graph Generation**: Preferential attachment with specified degree distributions
2. **Epidemic Simulation**: SIR model on different network topologies
3. **Vaccination Modeling**: Time-dependent vaccination strategies
4. **Parameter Optimization**: Gradient-based search for model parameters
5. **Real Data Fitting**: H1N1 pandemic analysis in Sweden

### Technical Implementation:
- **Libraries**: NetworkX, NumPy, Matplotlib, Plotly
- **Algorithms**: Preferential attachment, SIR dynamics, optimization
- **Visualization**: Interactive animations, confidence intervals

### Files:
- `HW03-ex1.ipynb`: Preferential attachment and epidemic modeling
- `HW03-ex2.ipynb`: Parameter estimation and real data analysis
- `HW03.pdf`: Comprehensive report with results

---

## 🛠 Technical Stack

### Programming Languages:
- **Python**: Primary implementation language
- **Jupyter Notebooks**: Interactive development and analysis
- **MATLAB**: Data format compatibility (.mat files)

### Key Libraries:
- **NetworkX**: Graph algorithms and network analysis
- **CVXPY**: Convex optimization
- **NumPy/SciPy**: Numerical computing
- **Matplotlib/Plotly**: Data visualization
- **Pandas**: Data manipulation

### Mathematical Concepts:
- Graph Theory & Network Analysis
- Linear Programming & Convex Optimization
- Probability Theory & Stochastic Processes
- Differential Equations & Dynamics
- Statistical Analysis & Parameter Estimation

---

## 🎯 Key Achievements

### Project 1:
- Implemented max-flow min-cut algorithms for network optimization
- Analyzed real traffic network data from Los Angeles
- Demonstrated price of anarchy in traffic systems
- Showed effectiveness of toll systems for optimal routing

### Project 2:
- Simulated continuous-time random walks on networks
- Analyzed consensus dynamics under different connectivity conditions
- Validated theoretical results with Monte Carlo simulations
- Studied variance propagation in opinion dynamics

### Project 3:
- Generated scale-free networks using preferential attachment
- Modeled epidemic spread with vaccination strategies
- Estimated real-world pandemic parameters using optimization
- Compared network topologies for epidemic resilience

---

## 📈 Results Highlights

- **Traffic Optimization**: Achieved system optimum through strategic toll implementation
- **Epidemic Modeling**: Successfully fitted H1N1 pandemic data with RMSE < 4
- **Network Analysis**: Demonstrated superior epidemic resilience of scale-free networks
- **Consensus Dynamics**: Validated theoretical convergence conditions empirically

---

## 🚀 Usage

Each project is self-contained with:
- Complete Jupyter notebook implementations
- Detailed mathematical explanations
- Visualization of results
- PDF reports with comprehensive analysis

To run any project:
1. Install required dependencies: `pip install networkx cvxpy numpy scipy matplotlib plotly`
2. Open the respective Jupyter notebook
3. Execute cells sequentially
4. Refer to the PDF report for detailed analysis

---

## 👨‍💻 Author

**Hojjat Miryavifard**
- Repository: [flow-networks-epidemics-projects](https://github.com/HMiry/flow-networks-epidemics-projects)
- Focus: Network dynamics, optimization, and mathematical modeling

---

## 📄 License

This project is for educational and research purposes. Please cite appropriately if used in academic work.
