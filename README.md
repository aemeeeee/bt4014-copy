# bt4014-project

cleaned_member.csv: dropped unnecessary columns, removed rows with missing gender
--> removeBD_cleaned_member.csv: for birthdate value that starts with '0000', remove these rows
--> imputeBD_cleaned_member.csv: for birthdate value that starts with '0000', not removing these rows, impute median age into these rows