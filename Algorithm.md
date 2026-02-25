בס"ד

###### **רבקה דיסלדורף**

**אלגוריתמים ומבני נתונים:**

**שאלה 1:**



int Question1(arr, sum, k):

 	        if k==arr.Length:

 					               return sum

        return Max(Question1(arr,sum+arr\[k],k+1),Question1(arr,0,k+1))

 

arr={1,2,3,-4,56,-234,908,8,90,-9,-1,18}

sum= Question1(arr,0,0)

nowTemp,s,e

for i=0 –  i<arr.Length – i++:

      nowTemp=0

          for j=0 – j<arr.Length – j++:

           nowTemp+=arr\[j]

           if nowTemp==sum:

              s=i

              e=j

print($"start {s} End {e}")

 



האלגוריתם עובר ברקורסיה ובוחר אם לקחת או לא לקחת את הנוכחי כדי שיגיע לסכום הגדול ביותר.

ואז עוברים על המערך ומחפשים את ההתחלה והסיום.

**שאלה 2:**



מבנה נתונים שהוא מערך של אוביקטים {val,date} + אוביקט שמכיל את הערך הכללי שהשתנה ואת השעה בה הוא השתנה.

Set(key,val):

 					        Arr\[key].val=val

        Arr\[key]. dateTime = dateTime.now()

Get(key):

       If arr\[key].dateTime>setAllNumber:

 		              Return arr\[key].val

        Return setAllNumber.val

SetAll(val):

       setAllNumber.val=val

       setAllNumber. dateTime = dateTime.now()

**שאלה 3:**



האלגוריתם עובר על הרשימה בשיטת ה- לקחת/לא לקחת אם האיבר הבא גדול/שווה לנוכחי אז יש את 2 האופציות וניקח או לא ניקח אבל אם זה קטן אז לא ניקח אותו. ונשרשר רשימה ואז נשנה את הרשימה שהתקבלה בפונקציה לרשימה החדשה שנוצרה. נמצא את הסידרה העולה הארוכה ביותר.

**שאלה 4:**



Int Question4(arr,sum,x,n):

      If n<0:

         Return 0

     If sum==x:

        Return Question4(arr,0,x,n-1)+1

     Elif sum+arr\[n]<=x:

        Return Question4(arr,sum+arr\[n],x,n-1) + Question4(arr,sum,x,n-1)

     Return Question4(arr,sum,x,n-1)

האלגוריתם סוכם את כמות תתי המערכים שמשלימים ל – x תתי המערכים הם לא ברצף.

סוכם את כל האופציות של תתי הקבוצה השונים שסכומם x.

**שאלה 5:**



Int Question5(S,T):

     Return Min(S,T)+1

האלגוריתם מחזיר את הערך הקטן + 1 כי אז בטוח שיצאה ביצה אחת לפחות מכל סוג.

