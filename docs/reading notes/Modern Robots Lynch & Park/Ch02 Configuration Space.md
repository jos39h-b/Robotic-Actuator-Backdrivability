# Ch. 2: Configuration Space

**Status:** first pass, pre-build
**Dates read:** 2026-12-17, 2026-12-18, 2026-12-19, 2026-12-21, 2026-12-22, 2026-12-23, 2026-12-24. 2026-12-26
**Book sections:** 2.1 to 2.8

## 1. What problem does this chapter solve?
(One or two sentences, in your own words.)

## 2. Key questions and answers
**Q: How many degrees of freedom does a spatial rigid body and a planar rigid body have, and why?**

A: A spatial rigid body has six degrees of freedom because point A has 3 position parameters, point B 
has 2 relative angles, and point C is a parameterized angle for the intersection of sphere A and sphere B. A planar 
rigid body has 3 degrees of freedom because of point A's positional parameters and point B's angle (from the x-axis).

**Q: What type of joints can be used to connect two links and what are their degrees of freedom?**

A: Technically, all 6 given joint types can be used on the two-link robot arm. A **revolute joint** has 1 DoF and constraints
to 1 rotational axis. A ** prismatic joint** has 1 DoF and constraints to one translational axis. **Helical joints** have 1 
DoF and constraints to one dependent rotational and translational path. **Cylindrical joints** have 2 DoF, can only be 
considered spatially, and translate over one axis and rotate about one axis. **Universal joints** have 2 DoF, can only be 
considered spatially, and move along two rotational axes. **Spherical joints** have 3 DoF, can only be considered 
spatially, and rotate about three axes. 

**Q: How would you calculate the degrees of freedom of a robot arm with four links (including the ground) with two revolute joints and one prismatic joint?**

A: Since the number of links (N = 4) and the number of joints (J = 3) are known, Grubler's formula can be used to find the degrees of freedom. Since both revolute and prismatic joints only have one joint DoF, $$f_i$$ = 1. The answer comes out to be: DoF = 3.

**Q: What are redundant constraints and singularities and how does it affect the DoF of a robot?**

A: Redundant constraints and singularities are situations when Grubler's formula does not accurately illustrate the degrees
of freedom. When there are two parallel links, and thus the joints provide the same constraint on the range of motion, one
joint becomes redundant. Then, with a joint that overlaps another because of a specific 
geometric orientation, the two joints act as one joint, which is called a singularity. These both change what numbers to
use in Grubler's formula. 

**Q: What are the three topologically distinct one-dimensional spaces and how are they represented?**

A: The first topologically distinct one-dimensional  space is $$S^1$$, and this is the shape of a "sphere". The second is
the Euclidean space, which is written as $$\mathbb{E}^1$$ but is written as $$\mathbb{R}^1$$ because values are usually
represented with real numbers. The final is a bounded subset of the Euclidean space, a line with a fixed bound, and can be
written as $$[a,b]\epsilon\mathbb{R}^1$$.

**Q: What is the difference between configuration contraints and velocity constraints and what does it mean for the C-Space
of the robot?**

A:

**Q: What is the difference between the task space and workspace and how are they related to the robot's structure and its
task?**

A: 

(Aim for 5 to 8 questions. Write the question first, then answer from memory.)

## 3. Key equations
| Equation | Plain-English meaning | When to use it |
|---|---|---|
| degrees of freedom = (sum of freedoms of the body) - (number of independent constraints) | N/A | Calculating degrees of freedom for a robot with a rigid body |
| $$dof = m(N-1-J)+ \sum_{i=1}^{J} f_{i}$$ | m = num. of DoF for the rigid body, N = num. of links, J = num. of joints, *i* = joint indicator, and $$f_{i}$$ = provided freedom of the *i*th joint | Used to calculate the DoF of a robot with links and joints when all joint constraints are independent. |
|$$L_1cos\theta_1 + L_2cos(\theta_1 + \theta_2) + ... + L_4cos(\theta_1 + ... +\theta_4) = 0$$ $$L_1sin\theta_1 + L_2sin(\theta_1 + \theta_2) + ... + L_4sin(\theta_1 + ... +\theta_4) = 0$$ $$\theta_1 + \theta_2 + \theta_3 + \theta_4 -2\pi$$| $$L_i$$ is the corresponding link and $$\theta_i$$ is the corresponding angle that the link is attached to | The equation describes the dependency of joint angles in a closed loop |
| $$A(\theta)\dot{\theta} = 0$$ | Pfaffian Constraints; $$g(\theta)$$ is the "integral" of $$A(\theta}$$ | The velocity constraints that they imply can be integrated to give equivalent configuration constraints |

## 4. How does this apply to my 2-link arm?
(Write the actual quantities for your arm. For example, give the
forward kinematics with your link lengths, or note a limitation.)
Code: `/sim/fk.py`

- If the project scope is to purely analyze the backdrivability of an actuator, a single revolute joint should be used to isolate the motion to a single degree of rotational freedom.

## 5. What did I get wrong or find confusing?
(Mistakes from exercises, misconceptions you fixed, and why.)
- I am confused about why a helical joint is only one degree of freedom and not two, since there is an angular change and a translational change.
- I found example 2.4 hard to understand: the difference between the dof of the open Rk system and the 5-link closed system. NTS: it
  may be easier to think of DoF as the number of independent motion paths.
- I still find topological equivalences hard to understand and am curious about how topological equivalence contributes to a robot's motion.
- Found the loop closure equations and the implicit representation of closed loops hard to understand initially.
- Found the holonomic constraints and the non-holonomic constraints hard to differentiate and conceptualize.
- Need more help understanding the Pfaffian constraints and how they relate to holonomic and non-holonomic constraints

## 6. Open questions
- [ ] Unresolved question
- [x] Resolved question (add the answer or link)
- [x] How does a 3D rigid body always having 6 degrees of freedom affect the mathematics?
      *Answer: Since 6 DoF is a rigid body's freedom in 3D, it can be used as the number m = 3 in Grubler's formula to calculate the degrees of freedom of a robot
      with joints and links.*
- [x] How are the degrees of freedom calculated if the joint constraints are not independent?
      *Answer: Question answered in Section 2.2.2, example 2.6, talking about redundant constraints and singularities. Redundant constraints and singularities
      change how links and joints are interpreted in Grubler's formula and require conceptual backtracking.*
- [ ] How does the shape topology affect the mathematics of the robot?

## 7. Connections
(Links to earlier chapters, to papers such as the Cheetah actuator
paper, and to your backdrivability goals.)
- x

## 8. Review prompts
(Three to five questions to quiz yourself on in a week. Reuse the
hardest ones from section 2.)
