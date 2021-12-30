
```
A -< B : A has one or more Bs, every B has an A
B >- A

A o-< B : A has one or more Bs, a B is optionally associated with an A
A -o< B : A has zero or more Bs, every B has an A
A o-o< B: A has zero or more Bs, a B is optionally associated with an A

Programs o-o< Questions : Q can be generic or associated with a specific program.  A program can have 0 or more program specific qs
           -< Requests >- Stage

Option A
Requests >- Request Assignment -< Volunteers
         >- Beneficiaries

Option B - works for 
Requests >- Volunteer
         >- Beneficiary 

Program -< Program Assignment >- Volunteer

User -o Volunteer
     -o Beneficiary
     -o Director
     -o Manager
Rule: Can't be both a director and a manager, other combos should be okay

```
