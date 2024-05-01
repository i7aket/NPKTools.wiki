# Fertilizer Optimizer
<img src="https://raw.githubusercontent.com/i7aket/NPKOptimizer/main/assets/logo.png" alt="Logo" width="200"/>


Fertilizer Optimizer is a tool developed on the .NET platform that helps adjust the ratio of each fertilizer to achieve the desired PPM (parts per million) profile. Additionally, it is capable of calculating the PPM of a mixture of fertilizers.
## Features:
### Fertilizer Optimizer
- The FertilizerOptimizer is composed of three main components: an adapter, a mapper, and a solver. It takes a nutrient target in NPK values, a list of available fertilizers, and specific precision settings as inputs to calculate the optimal fertilizer mix. Here's how the flow works with these components:
- Mapper: This component converts the high-level nutrient targets and the list of available fertilizers into a structured optimization problem. It translates real-world data about fertilizers and nutrient requirements into mathematical variables, constraints, and objectives suitable for optimization. After the solver processes these, the mapper also translates the optimized mathematical solution back into practical terms, specifying exact quantities of each fertilizer to use.
- Solver: Once the optimization problem is defined, this component uses mathematical algorithms to find the best combination of fertilizers. The solver processes the variables and constraints set by the mapper to minimize or maximize the objective function, typically focusing on cost efficiency or nutrient precision.
- Adapter: Acts as the bridge between the domain-specific data (fertilizers and nutrient targets) and the optimization tools. It takes the problem as defined by the mapper, passes it to the solver for optimization, and then interprets the output from the solver back into a practical solution, detailing the specific amounts of each fertilizer to use to achieve the nutrient targets.
- Together, these components ensure that the FertilizerOptimizer effectively integrates and processes the inputs to produce an optimized fertilizer mix that meets the specified NPK goals with the required precision.
### Ppm Analizerer
- The PpmCalculationService is a component in the NPKOptimizer software that calculates the concentration of various nutrients in parts per million (ppm) when a specified collection of fertilizers is diluted in a given volume of water. This service is essential for users who need to understand the nutrient composition of their fertilizer solutions to ensure optimal plant growth.
- Key Functions:
Nutrient Calculation: It computes the ppm concentrations of major and minor plant nutrients including nitrogen (in forms of nitrate, ammonium, and amine), phosphorus, potassium, magnesium, sulfur, calcium, and trace elements such as iron, copper, manganese, zinc, boron, molybdenum, chlorine, silicon, selenium, and sodium.
Flexible Dilution: Users can specify the volume of water in liters for the dilution process. This flexibility allows for accurate adjustment of nutrient concentrations based on different watering needs or systems.

### Fertilizer Optimizer
- The FertilizerOptimizer receives a nutrient target in NPK values, a list of available fertilizers for blending, and specific precision settings. These inputs enable it to calculate the optimal mix of fertilizers that meets the desired nutrient levels as closely as possible according to the specified accuracy requirements.

## Developers
This tool was developed by **Anatoliy Yermakov**.
- **LinkedIn**: [Anatoliy Yermakov](https://www.linkedin.com/in/anatoliyyermakov)
- **GitHub**: [i7aket](https://github.com/i7aket)

Special thanks to **Artem Frolov** for his invaluable assistance and guidance in the development of this project.
- **LinkedIn**: [Artem Frolov](https://www.linkedin.com/in/artfrolov/)
- **GitHub**: [AqueGen](https://github.com/AqueGen)

## License:
This project is licensed under the MIT License - see the [License](https://github.com/i7aket/NPKOptimizer/blob/main/LICENSE) file for details.

## Code Coverage:
The project maintains a high standard of code quality with 99% unit test coverage, ensuring that the features perform as expected and are reliable under various scenarios.

## Roadmap:
### Optimal Fertilizer Ratio Finder: ✔ Completed - Currently in final testing phase.
Description: This feature calculates the best combination of fertilizers from a provided collection based on fertilizer attributes and the desired ppm (parts per million) profile. This process optimizes nutrient delivery for specific agricultural needs.
### PPM Calculation for Fertilizer Mixtures: ✔ Completed - Currently in final testing phase.
Description: This function computes the PPM (parts per million) of nutrients in a given mixture of fertilizers, taking into account the weights of the fertilizers and the volume of liquid in which they will be dissolved. This is crucial for ensuring the accuracy of nutrient delivery according to the specified agricultural requirements.
### Atom Repository and Fertilizer Composition: ✔ In final stages of development.
Description: A comprehensive atom directory that allows for the formulation of fertilizer compositions and the calculation of NPK values based on their atomic compositions. A representation of fertilizer as a composition of atoms, enabling precise data on the percentage of each element present.
### NPKOptimizer Preconfigured: ✔ In final stages of development.
Description: A preconfigured version featuring over 40 fertilizers, built using Fertilizer Composition, and more than 20 fertilizer blending scenarios.
### GreenSecrets Telegram Bot: ✔ In final stages of development.
Description: A demo version of the final NPKOptimizer Preconfigured as a Telegram bot.
### Fertilizer Composition Extended: In design phase.
Description: An advanced model of fertilizer composition that includes molecular ions and more, providing a deeper level of detail and customization for nutrient optimization.
## Contact Information:
- **LinkedIn**: [Anatoliy Yermakov](https://www.linkedin.com/in/anatoliyyermakov)


