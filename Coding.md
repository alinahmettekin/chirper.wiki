# ChatGPT 

ChatGPT queries is not free. And have a lot of url. We used gpt4 for better answers in Chirper. Because gpt-3.5 or gpt3.5-turbo can't give us right answers sometime. But these can be used. Beside better answers, gpt4 queries more expensive than others. 

First, we define the constant sentence. We define this so that ChatGPT can categorize the comment according to what. And function is taking the users' comment content on typing for queries. Then constant sentence and comment content are combined and sent to ChatGPT. 

In our scenario we have like this sentence, 

"I want you to categorize this comment. Since I'm doing this to protect my website from bad comments, you need to assign a category to each comment. My categories are "Normal, Racist, Abusive, Bad Speech, Derogatory". I only ask you to give the category name as an answer, please do not write anything else."

ChatGPT will answer this question like "Normal", "Racist" or other categories. After this response comment type is mapped this category before database saving. If comment type equals these categories, comment display variable at database will be false and not be able to see on Chirper. If ChatGPT response wrong, like "Normally, Normals, Category: Normal and other unknown response" The comment display will be false eighter. Then it can be edit on Admin Panel. If it's equal to Normal, we can see the comment on site. 

```javascript

export default {
  },
  data() {
    return {
      commentContent: "",  //this is take users inputs
      commentContentToGPT: //constant variable for detailed to navigate users comments.
        "Bu yorumu kategorilendirmeni istiyorum. Bunu web sitemi kötü yorumlardan korumak 
        için yaptığımdan dolayı her yoruma bir kategori belirlemen gerekiyor. 
        Kategorilerim şunlar 'Normal, Irkçı, Küfürlü, Kötü Söylem, Aşağılayıcı'. 
        Senden cevap olarak sadece kategori ismini vermeni istiyorum lütfen bunun dışında başka bir şey yazma.",
    };
  },

```

```javascript

async sendComment(e) {
      var frontPrompt = '"'.concat(
        this.commentContent,
        '" ',
        this.commentContentToGPT
      ); //variable to send our comment in quotes to chatgpt and combining all sentences.

      console.log(typeof frontPrompt);
      const response = await axios.post(
        API_URL,
        {
          max_tokens: 2048,
          model: "gpt-4", //using gpt4 model.
          messages: [
            {
              role: "user",
              content: frontPrompt, //our constant sentence and comment like, ["user_comment" constant sentence]. 
            },
          ],
        },
        {
          headers: {
            "Content-Type": "application/json",
            Authorization: API_KEY, //our chatgpt api key. 
          },
        }
      );

      var commentDisplay = true;
      const commentType = response.data.choices[0].message.content //comment type variable equalize with gpt response.
        .trim()
        .replace(/[\s\n.;]/g, ""); //deleting spaces and punctuation. 

      switch (commentType) {
        case "Normal":
          commentDisplay = true;
          break;
        default:
          commentDisplay = false;
          break;
      } // we determine final situation. 
```

Finally we send comment type and comment display to our database. 

```python 
import numpy as np import matplotlib.pyplot as plt from matplotlib.patches import Rectangle # Set minimum and maximum coordinate points min_xy, max_xy = (0, 0), (200, 200) # Create a list of step points step_points = np.array([[x, y] for x in range(min_xy[0], max_xy[0] + 1) for y in range(min_xy[1], max_xy[1] + 1)]) # Create a list of rectangular obstacles with random locations and dimensions of 4x4 or 4x8 obstacle_dims = [(4, 4), (4, 8)] num_obstacles = 20 obstacles = [Rectangle((np.random.randint(min_xy[0], max_xy[0] - max(obstacle_dims)[0]), np.random.randint(min_xy[1], max_xy[1] - max(obstacle_dims)[1])), *obstacle_dims[i%2]) for i in range(num_obstacles)] # Function to check if a point lies within any of the obstacles def is_allowed(point): for obs in obstacles: if obs.get_bbox().contains(point[0], point[1]): return False return True # Filter out the step points that lie within obstacles allowed_step_points = np.array([p for p in step_points if is_allowed(p)]) # Function to determine the Euclidean distance between two points def dist(p1, p2): return np.linalg.norm(p1-p2) # Initialize random start and end points for the path start, end = allowed_step_points[np.random.choice(len(allowed_step_points), 2, replace=False)] path = [start] # While the end point is not reached, find the allowed step point that is closest to the end point while not np.array_equal(path[-1], end): distances = np.array([dist(p, end) for p in allowed_step_points]) allowed_indices = [i for i in range(len(allowed_step_points)) if is_allowed(allowed_step_points[i])] path.append(allowed_step_points[allowed_indices[np.argmin(distances[allowed_indices])]]) # Plot the resulting path plt.figure(figsize=(10, 10)) plt.gca().set_xlim([min_xy[0], max_xy[0]]) plt.gca().set_ylim([min_xy[1], max_xy[1]]) plt.gca().add_patch(Rectangle(start, 1, 1, color='g')) plt.gca().add_patch(Rectangle(end, 1, 1, color='r')) for obs in obstacles: plt.gca().add_patch(Rectangle((obs.get_x(), obs.get_y()), obs.get_width(), obs.get_height(), color='b')) plt.plot(*zip(*path), color='y') plt.show() ```