# Full symmetric matrices

    i – row index
    j – column index
    A_ij   - matrix element 

Matrix as a list :   J <= i :  a11, a21, a22, a31, a32, a33, … 
Note that the length of the i’th row is  equal to i, so the matrix can be stored as a list without loss of information.
     
#  Sparse Symmetric Matrices  -- many zero’s 

Now, if we store only non-zeros, addition information is needed.  For each non-zero  there is a row index and a column index as well as a value --    i,j, aij.  But to store all three is redundant.    Suppose there is always a non-zero  diagonal element.  Then  a list of the non-zero values  accompanied by a column index along with a vector that specifies the end of each row, includes all the information needed.
 Suppose the non-zero  elements  are a11 = c1, a22 = c2, a31 = c3 a33 = c4 of a 3x3  symmetric matrix has  4  non-zero values that could be stored as:
 
    c1, icol=1
    C2 icol=2
    C3 icol=1
    C4 icol=2

Along with an array, say irend(:),  that indicates the end of each row, namely  (1,2,4)  .  So the parameters for a sparse matrix are: nz – the number of non-zero elements and   n – the size of the matrix.  The data structure then require three arrays:

     REAL(8) :: c(nz)
     Integer ::  ic(nz), irend(n) 

Where the array ic(:) designates the column.  So, from a memory point of view, a sparse representation is only efficient if at most half the matrix is zero.

An example of a sparse matrix is the interaction matrix for a large expansion.   Notice that nz  may be close to (n)^2  which could require an integer(8) type, but usually that  size would be  a parallel calculation that can reduce the size.  But it is important to remember

# Sparse  lists of matrix elements. 

 In this case we have a list of integrals and their coefficients instead of a single numerical value.   Previous implementations have not thought of matrix elements as objects and did not provide tools for printing them. It is something we should attempt.  The fundamental quantity  is now  a list of integrals and their coefficients.  Let’s suppose k=-1 is an  I-integral and k>= 0 is an R-integral.  So, one index  identifies the integral (it might have to be k and an 
index).   So the basic list could be a sequence of items of the type

           Index(nint), coeff(nint) , ic(nint) , irend(n)

Where nint is the number of integrals in the list and Index is the label for the integral in canonical form.   But in this form, ic(nint) would have the same value numerous times so a more efficient form would be 

          Index(nint), coeff(nint), iend(nz),  icend(nz), irend(n)

Problem:   
1. 	Determine the structure of the 3x3 matrix if the non-zero matrix elements for c_i have  i integrals. 

2.	What would happen if the diagonals are missing?
 
3.      Take the output from RANGULAR, before sorting, and arrange into list format.

   