# bt4014-project

## Data Files:
1. **cleaned_member.csv**: 
   - Dropped unnecessary columns.
   - Removed rows with missing gender values (which also have invalid birthdates).
   - This file represents the base cleaned dataset after handling missing gender values and irrelevant columns.

2. **removeBD_cleaned_member.csv**: 
   - Rows with `birthdate` values that start with `'0000'` were removed. This was done to handle invalid or placeholder birthdate values.

3. **imputeBD_cleaned_member.csv**: 
   - Instead of removing rows where the `birthdate` starts with `'0000'`, the median age was imputed for these rows. This approach ensures that no data is lost, and the dataset can be used for further analysis.
  
4. **cleaned_restaurant.csv**:
   - Dropped unnecessary columns
   - Removed na 
