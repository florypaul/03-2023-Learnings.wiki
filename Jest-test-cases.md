When writing test cases try to use the function rather than trying to write the code in test cases to look just like the function

example -
in function


       function compareVal(value){
            if(value !=='abc'){
                return errorMsg = 'wrong abc usage';

           }
       }

In test case

        const errorMsg = compareVal(value);
        expect(errorMsg).toBeTruthy();

---------------------------------------------------------------

function that will receive a table - you need to check if the table heading matches the fixed table heading list

         function validateTableHeading(table){
            ... some code to validate table heading matches heading list

         return errorMsg = 'invalid'

         }

test case - instead of write the functionality of how the validation was done 
// concentrate on the just the input and return value to a function 

         const {errorMsg} = validateTableHeading(table);
         expect(errorMsg).toContain('some error if fixed else check truthy');

-------------------------------------------------------------------------------

For using const file = new File ();
we need to include blob to the code

1. Install blob 'npm i --save blob-polyfill (include in devdependencies - in the package.json)
2. import {Blob} from 'blob-polyfill'
3. in your function include 'global.Blob = Blob' this will help in creating the expected file using File object
4. check if you need to declare the module if blob-polyfill is not supported in your code
'declare module 'blob-polyfill'
