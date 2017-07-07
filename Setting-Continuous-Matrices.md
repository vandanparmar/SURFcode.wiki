`simulate_cont.setABC(A,C=None,B=None)`
to set the 3 matrices of a `simulate_cont` object.



To set any of the three individually,
 
    example.setA(A)
    example.setB(B)
    example.setC(C)

Random matrices can be generated using,

    st.random_mat(a,b)
for a random a x b matrix.

    st.random_nsd(n)
for a random n x n negative semi-definite matrix.


