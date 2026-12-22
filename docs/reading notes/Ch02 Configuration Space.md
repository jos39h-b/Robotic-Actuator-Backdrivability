# Ch. 2: Configuration Space

**Status:** first pass, pre-build
**Dates read:** 2026-12-17, 2026-12-18, 2026-12-19, 2026-12-21, 2026-12-22
**Book sections:** 2.1 to 2.8

## 1. What problem does this chapter solve?
(One or two sentences, in your own words.)

## 2. Key questions and answers
**Q: How many degrees of freedom does a spatial rigid body and a planar rigid body have and why?**

A: A spatial rigid body has six degrees of freedom because point A has 3 position parameters, point B 
has 2 relative angles, a point C is a parametrized angle for sphere A and sphere B intersection. A planar 
rigid body has 3 degrees of freedom because of point A positional parameters and point B angle (from x-axis).

**Q: What type of joints can be used to connect two links and what are their degrees of freedom?**

A: Technically all 6 given joint types can be used on the two-link robot arm. **Revolute joint** has 1 DoF and constraints
to 1 rotational axis. **Prismatic joint** has 1 DoF and constraints to one translational axis. **Helical joints** have 1 
DoF and constraints to one dependent rotational and translational path. **Cylindrical joints** have 2 DoF, can only be 
considered spatially, and translates over one axis and rotates about one axis. **Universal joints** have 2 DoF, can only be 
considered spatially, and moves along two rotational axes. **Spherical joints** have 3 DoF, can only be considered 
spacially, and rotates about three axes. 

**Q: How would you calculate the degrees of freedom of a robot arm with four links (including the ground) with two revolute joints and one prismatic joint?**

A: Since the number of joints (N = 4) and number of joints (J = 3) are known, the Grubler formula can be used to find the degrees of freedom. Since both revolute and prismatic joints only have one joint DoF, $$f_i$$ = 1. The answer comes out to be: DoF = 3.

**Q: What are redundant constraints and singularities and how does it affect the DoF of a robot?**

A: 

(Aim for 5 to 8 questions. Write the question first, then answer from memory.)

## 3. Key equations
| Equation | Plain-English meaning | When to use it |
|---|---|---|
| degrees of freedom = (sum of freedoms of the body) - (number of independent constraints) | N/A | Calculating degrees of freedom for a robot with rigid body |
| $$dof = m(N-1-J)+ \sum_{i=1}^{J} f_{i}$$ | m = num. of DoF for the rigid body, N = num. of links, J = num. of joints, *i* = joint indicator, and $$f_{i}$$ = provided freedom of the *i*th joint | Used to calculate the DoF of a robot with links and joints when all joint constraints are independent. |

## 4. How does this apply to my 2-link arm?
(Write the actual quantities for your arm. For example, give the
forward kinematics with your link lengths, or note a limitation.)
Code: `/sim/fk.py`

- If the project scope is to purely analyze the backdrivability of an actuator, a single revolute joint should be used to isolate the motion to a single degree of rotational freedom.

## 5. What did I get wrong or find confusing?
(Mistakes from exercises, misconceptions you fixed, and why.)
- I am confused about why a helical joint is only one degree of freedom and
  not two since there is a angular change and a translational change.
- I found example 2.4 hard to understand the difference between the dof difference
  of the open Rk system and the 5 link closed system. NTS: it may be easier to think of
  DoF as the number of independent motion paths.

## 6. Open questions
- [ ] Unresolved question
- [x] Resolved question (add the answer or link)
- [ ] How does a 3D rigid body always having 6 degrees of freedom affect the mathematics?
- [ ] How is the degrees of freedom calculated if the joint constraints are not independent?

## 7. Connections
(Links to earlier chapters, to papers such as the Cheetah actuator
paper, and to your backdrivability goals.)
- 

## 8. Review prompts
(Three to five questions to quiz yourself on in a week. Reuse the
hardest ones from section 2.)
