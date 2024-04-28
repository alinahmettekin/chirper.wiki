# ChatGPT 

ChatGPT queries is not free. And have a lot of url. We used gpt4 for better answers in Chirper. Because gpt-3.5 or gpt3.5-turbo can't give us right answers sometime. But these can be used. Beside better answers, gpt4-turbo queries more expensive than others. 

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
        case "Bad Speech":
          commentDisplay = false;
          break;
        case "Racist":
          commentDisplay = false;
          break;
        case "Abusive":
          commentDisplay = false;
          break;
        case "Derogatory":
          commentDisplay = false;
          break;
        default:
          commentDisplay = true;
          break;
      } // we determine final situation. 
```

Finally we send comment type and comment display to our database. 