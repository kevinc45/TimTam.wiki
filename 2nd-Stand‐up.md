# 2st Stand-ups Presentation
## Problem Space Recap
Our research shows that over 30% of pedestrians in Australia are distracted by their phones while crossing streets, leading to accidents. More than 95% of smartphone users are aged 18 to 29, making them our target audience. Our project focuses on phone use during road crossing rather than phone addiction because the term addiction refers to specific symptoms and mental consequences. From the user research, we observed that users tend to use their phones at familiar intersections but avoid doing so in unfamiliar places. This highlights the importance of improving situational awareness rather than addressing addiction.

## Aim and Solution
Our goal is to shift pedestrians' attention from their phones while they wait for the green light. We found that people often focus on their phones and cross immediately after hearing the crossing signal, without checking their surroundings. To address this, we propose a game-based solution by installing equipment on both sides of the street. Pedestrians can kick ingredients to match a menu and when the light turns green, the game ends and reminds them to cross safely. This approach reduces risky phone use while keeping pedestrians aware of their environment.

## Design Concept
Our design will be implemented at an intersection with two screens placed on the ground on both sides of the crosswalk. For prototyping, we will use a single screen split into two, representing two players. The game is developed using Unity and Arduino. Unity manages the user interface and game logic, while Arduino connects to sensors that detect the distance between the user's feet and the ingredients, enabling the kicking action.

## Prototype Presentation
The game has reached its initial stage, operating in a loop and displaying a "Win condition" when both players complete the randomly assigned recipe at the start. When an ingredient is triggered to move, it shifts to the opposite side at a random position.

## Next Plan
- Improve both Arduino readings
- Conduct user testing
- Improve usability 