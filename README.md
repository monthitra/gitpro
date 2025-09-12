echo "Log File" > log.txt
echo "Report File" > report.txt

git add log.txt
git commit -m "เพิ่ม log.txt"

git add report.txt
git commit -m "เพิ่ม report.txt"

git log --oneline
git reset --mixed HEAD~2
git add .
git commit -m "เพิ่ม log และ report พร้อมกัน"



git checkout -b feature/summary
echo "สรุปการใช้ Git reset และ amend" > summary.txt

git add summary.txt
git commit -m "เพิ่ม summary.txt"
git push origin feature/summary

