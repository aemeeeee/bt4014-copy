# BT4014 Project - Group 1

## Data Files:
1. **cleaned_member.csv**: 
   - Dropped unnecessary columns.
   - Removed rows with missing gender values (which also have invalid birthdates).
   - This file represents the base cleaned dataset after handling missing gender values and irrelevant columns.

2. **removeBD_cleaned_member.csv**: 
   - Rows with `birthdate` values that start with `'0000'` were removed. This was done to handle invalid or placeholder birthdate values.

3. **imputeBD_cleaned_member.csv**: 
   - Instead of removing rows where the `birthdate` starts with `'0000'`, the median age was imputed for these rows. This approach ensures that no data is lost.
  
4. **cleaned_restaurant.csv**:
   - Dropped unnecessary columns.

5. **sorted_cleaned_train_updated.csv**:
   - Merge customer and restaurant data with booking data.
   - Removed cancelled and no-show bookings.
   - Reservation purposes in Chinese were translated to English.
   - One-hot encoding for categorical variables.

6. **sampled_train_(1/2/3).csv**
   - Sample of size 10,000 from cleaned training dataset.

## Data Preparation Files:
1. **Member_Cleaning.ipynb**

2. **Restaurant_Cleaning.ipynb**

3. **Train_Data_Cleaning.ipynb**

## Algorithm Files
1. **LinUCB_Homo.ipynb**
2. **LinUCB_Hetero.ipynb**
3. **CTS.ipynb**

## Analysis Files
1. **Comparison_Graphs.ipynb**