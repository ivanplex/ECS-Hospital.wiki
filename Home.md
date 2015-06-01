Welcome to the ECS-Hospital wiki!


**Specification** <br>
The aim of this coursework is to construct a simple simulation of a hospital. This hospital will
admit patients with particular illnesses and they will be treated by a team of specialist
doctors and surgeons to make them better.
You are not required to have any knowledge of hospitals or medicine in order to complete
this coursework and no medical accuracy is claimed in the representation of illnesses and
medical practices presented here.
The hospital may bear some superficial similarities to a real hospital but is grossly simplified
and in most cases likely to be quite different to how a real hospital might work.
Your task is to implement the specification as written.
No marks will be awarded for deviating from the specification in order to increase the
realism of the hospital in fact it may well cost you marks and make it much harder to use the
test harnesses provided.

**How ECS Hospital works** <br>
For this coursework you are expected to follow the specification of the hospital, doctors and
patients as set out below. This will not correspond exactly to a real hospital or doctors in
reality but we have chosen particular aspects for you to model that help you to
demonstrate your Java programming.
There are a number of people, buildings and procedures that contribute to this simulation.
For our purposes these include:
Patients: Patients will arrive at the hospital with a particular illness. This illness
needs to be treated by the doctors. Once it has been treated and the patient has recovered
they can be discharged from the hospital.
a Hospital: For our purposes a hospital has a ward for patients and a number of
operating theatres. Patients are admitted to a ward, treated, sometimes in an operating
theatre, put back in a ward to recover and then discharged from the hospital.
Doctors : The hospital will be staffed by a number of doctors. The doctors may have
particular specialisms that let them treat particular illnesses. Some illnesses can only be
treated by doctors with the correct specialism.