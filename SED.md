### Delete 
`sed -i ''  '/^text to delete/ d' file.txt`

### Replace 
<img width="781" alt="image" src="https://github.com/user-attachments/assets/3eed0d68-b728-456f-827e-339c05041ba2">

[https://stackoverflow.com/questions/38678692/shell-script-edit-files-line](https://stackoverflow.com/questions/38678692/shell-script-edit-files-line)

--- 
### Edit file in place 
`sed -i '' 's/STRING_TO_REPLACE/STRING_TO_REPLACE_IT/g' filename`
<img width="785" alt="image" src="https://github.com/user-attachments/assets/c7ff0fcf-9bf2-4585-964f-9b6cd3da5eed">

[https://stackoverflow.com/questions/12696125/sed-edit-file-in-place](https://stackoverflow.com/questions/12696125/sed-edit-file-in-place)

---
### Append 

<b> Append at the end of the file is usually done but `echo` but it can also be done with `sed`. </b> 
</br>

`$ echo "This is last line" >>file`

<b> OR </b> 

`sed -i -e '$a\'$'\n''This line was appended at the end.' test.txt`
<img width="787" alt="image" src="https://github.com/user-attachments/assets/185f4785-0a1b-4bb6-9358-1cc82ec58a13">
[https://stackoverflow.com/questions/61144810/how-to-append-a-line-at-the-end-of-the-file-using-sed](https://stackoverflow.com/questions/61144810/how-to-append-a-line-at-the-end-of-the-file-using-sed)


--- 
### Comment out a line 
`sed -i '\%foo-keyword% s/^/#/' file`
<img width="780" alt="image" src="https://github.com/user-attachments/assets/ed467120-e36c-464b-a69f-6477a5635784">

[https://askubuntu.com/questions/1139756/add-pound-sign-at-begining-of-the-line-matching-search-string-file-path](https://askubuntu.com/questions/1139756/add-pound-sign-at-begining-of-the-line-matching-search-string-file-path)


### Uncomment line 
`sed '/bean/s/^# *//' file.txt`
<img width="805" alt="image" src="https://github.com/user-attachments/assets/2dc3e9c0-0d80-40fc-9864-a45a50737b38">


[https://stackoverflow.com/questions/22119407/how-to-find-a-pattern-in-file-entry-remove-leading-hash-and-redirect-all-entrie](https://stackoverflow.com/questions/22119407/how-to-find-a-pattern-in-file-entry-remove-leading-hash-and-redirect-all-entrie)