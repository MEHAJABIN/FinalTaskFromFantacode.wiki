## ANSWERS:

### 1. The SQL QUERY to get total score of each user is,

      SELECT UserID,Name, Email 
     
      FROM userTable

      SELECT UserID,ScoreID,max(Score)as max_Score

      GROUP BY UserID

      HAVING SUM(max_Score)

      ORDER BY total_scores;





### 2.  API code for GET total scores in Descending order

        
         Public async Task<IEnumerable<Score>>GetInDesc( int Scores, int UserID, string Name, string Email)
              
         var score = _task.Scores
                 
         .Join(_taskContext.Users, comb=> comb.UserID, u =>  u.UserID,
         (comb,u) =>
          new Score 
           {
             UserID =comb.UserID,
             Name = comb.Name,    
             Email = comb.Email                                                                                                                                    
          });
         score  = score
     
        .Join(_task.Scores, comb => comb.UserID, s => s.UserID,
        (comb,s) =>
        {
           UserID = comb.UserID,
           Name = comb.Name,
           Email = comb.Email,
           Scores = s.Scores,
           Scorelog = l
        });

       If(UserID != null) 
       {
           score = score.Where(u => u. UserID == UserID);
       }    
                  
       If(Name != null) 
       {
          score = score.Where(u => u. Name == Name);
       }              

      If(Email != null) 
      {
         score = score.Where(u => u. Email == Email);
      } 
                  
     If(Scoresl != null) 
     {
        score = score.Where(s => s. Scores == Scores);
     }                      
        
     var result = await score
     .GroupBy(x => x.UserID)
     .Select(g => 
     new Score
     {
         UserID = g.FirstOrDefault().UserID,
         Name = g.FirstOrDefault().Name,
         Email = g.FirstOrDefault().Email,
         Scores = g.FirstOrDefault().Scores,
         Scorelogs = g.Select(l => l.Scorelog).ToList()
        .OrderBy total_scores DESC;
     }).ToListAsync();

      return  result.ToList();
    }




### 3.  Javascript code for arrange total score values in to Ascending order

        <script>
        function getScores(){ 
          function reqListener(){
            console.log(this.responseText);
          }
       var  xhr = new XMLHttpRequest();
       xhr.addEventListener(‘load’, reqListener);
       xhr.open(‘GET’, ‘https://localhost:44392/api/scores?sort_by=userid&order_by=asc=’+UserID.value,true);
       xhr.setRequestHeader(‘Content-Type’,’application/json’);
       xhr.send(UserID);
       }


### 4. Javascript code for finding Highest score from the final score list

            <script>
            function getHighestcore() {
            document.getElementById("score").innerHTML = Math.max(score);
             function reqListener(){
             console.log(this.responseText);
            }
           var  xhr = new XMLHttpRequest();
           xhr.addEventListener(‘load’, reqListener);
           xhr.open(‘GET’, ‘https://localhost:44392/api/scores?sort_by=userid&order_by=desc=’+UserID.value,true);
           xhr.setRequestHeader(‘Content-Type’,’application/json’);
           xhr.send(UserID);
         }
        </script>


### 5.  C# code to Find the smallest score from List obtained in Question 1.
    
           using System;  
            public class Score
            {  
              public static void Main() 
              {
                 int[] scr= new int[8];
                 int i, min, n;
	         Console.Write("30,11,199,49,9,0,19,98 :");
	         n= Convert.ToInt32(Console.ReadLine());  
   
                 Console.Write("Input {0} elements in the array :\n",n);
                 for(i=0;i<n;i++)
                  {
	             Console.Write("element - {0} : ",i);
		     scr[i] = Convert.ToInt32(Console.ReadLine()); 
                  }
                    
                       min = scr[0]; 
                   
                     for(i=1; i<n; i++)
                     {
                        if(scr[i]<min)
                        {
                         min = scr[i];
                       }
                    }   
                Console.Write("Minimum element is : {0}\n", min);
   
              }	
            }

 ## Output : Smallest value = 0
             


                   
### 6.  POST API for adding scores to the score table


	<script>
        function POST(){
        function reqListener(){
        console.log(this.responseText);
        if(userid == null){
         alert(“Added Successfully”);
        } else
          {
          alert({"error": "Invalid User Id"});
          }
       }

     var  UserID = documentforms[“AddScoreform”][“UserID”].value;
     var  Score  = documentforms[“AddScoreform”][“Score”].value;

      const body ={
        UserID : UserID,
        Score : Score
      };
      
       var  xhr = new XMLHttpRequest();
        xhr.addEventListner(“load”, reqListener);
        xhr.open(“POST”, “https://localhost:44392/api/user/score”,true);
        console.log(body);
        xhr.setRequestHeader(“Content-Type”,”application/JSON”);
       xhr.send(JSON.stringify(body));	
     };
    </script>

## RESULT:
   error : Invalid User Id



### 7.  SQL Query Get the Score of User Id 3 along with Name and Email from the tables mentioned in Question 1. 

        SELECT UserID, Name, Email, FIND_IN_SET( Score,(    
      
        FROM  userTable)
       
        ) AS UserID
      
        FROM scoreTable
    
        WHERE UserID =  '3'
 



       
    
### 8.  an HTTP GET API for to retrieve score by user. 

          [HttpGet("GetById")]
          public async Task<Response<User>> GetById([FromQuery]long? id)
          {
            if (id == null)
            {
               return Response<User>.CreateResponse(false, "Please provide valid User Id.", null);
            }
            try
            {
                var ExistingUser = await _userService.GetById(id.GetValueOrDefault());
                if (ExistingUser == null)
                {

                    return Response<User>.CreateResponse(false, "Invalid User", null);
                }

                return Response<User>.CreateResponse(true, "Successfully uploaded.", ExistingUser);
            }
            catch (Exception e)
            {
                return Response<User>.CreateResponse(false, e.Message, null);
            }
        }













        
      
              
          