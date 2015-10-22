Additive Rule Pseudo code

``
    
    1. Initialize Y and B

    2. Let Ytemp=Y; Btemp=B;

    3. Repeat

    4:      update A_t for each type t, L_t=||A_t||_F (A_t is computed based on Ytemp)

    5:      update B_{tt'} for each t'>t 
            Btemp=Btemp+1/L_B*(Bleft-Bright);
            //Bleft and Bright is computed based on Btemp;
            Bold=B;
            B=max(Btemp,10^-9) //B is the positive projection of Btemp
            Btemp=B+(a_r-1)/a_{r+1}*(B-Bold);
            

    6:      for each vertex u in V

    7:           update Ytemp(u) with: Ytemp(u)=Ytemp(u)+1/L*(Yleft-Yright);
                 //Yleft and Yright is computed based on Ytemp(u) too, not Y(u)

    8:           Y(u)old=Y(u)

    9:           Y(u)=max (Ytemp(u), 10^-9); //Y is the positive projection of Ytemp(u)

    10:          Ytemp(u)=Y(u)+(a_r-1)/a_{r+1}*(Y(u)-Y(u)old)

    11: Until converges

    12: Normalize Y into L-1 Norm
    13: Return Y and B

"

Bugs in DBright/DBdown:
 in line 72--75 in additive.java
        for(Vertex u:cand){

            dBright.get(u.getType()).add_assign(

                u.getLabel().times(u.getLabel().transpose()));

        }

It is not correct, The correct implementation:
assume Y is a matrix with n times k


    for each vertex u

        for each i=1 to k

            for each j=1 to k

                dBright.get(u.getType())[i][j]+=Y(u,i)*Y(u,j);




