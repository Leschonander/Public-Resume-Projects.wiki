`   
    
    requestURL <- "https://api.twitter.com/oauth/request_token"
    accessURL <- "https://api.twitter.com/oauth/access_token"
    authURL <- "https://api.twitter.com/oauth/authorize"
    #
    library(ROAuth)
    library(twitteR)

    api_key <-"YOUR API KEY HERE"
    api_secret <- "SECRET API HERE"
    access_token<-"YOUR TOKEN HERE"
    access_secret <- "YOUR SECRET TOKEN HERE"

    setup_twitter_oauth(api_key,api_secret,access_token,access_secret)

    searchTwitter("iphone")
    ethereum<- searchTwitter("Ethereum" ,n=250,lang = "en")`

Following line of code above uses TwitteR to use the API Key for R to look at tweets. While other search methods can be preformed for this project I just used the basic search method to look at 250 tweets related to Ethereum. 

`

    ether<- searchTwitter("ethereum", n=3000, lang= "en")
                       
    ether_text <- sapply(ether, function(x) x$getText())
    ether_text_corpus <- Corpus(VectorSource(ether_text))

    ether_text_corpus <- tm_map(ether_text_corpus, removePunctuation)
    ether_text_corpus <- tm_map(ether_text_corpus, content_transformer(tolower))
    ether_text_corpus <- tm_map(ether_text_corpus, function(x)removeWords(x,stopwords()))

    removeURL <- function(x) gsub("http[[:alnum:]]*", "", x)
    ether_text_corpus <- tm_map(ether_text_corpus, content_transformer(removeURL))

    ether_2 <- TermDocumentMatrix(ether_text_corpus)
    ether_2 <- as.matrix(ether_2)
    ether_2 <- sort(rowSums(ether_2),decreasing=TRUE)

    head(ether_2, 10)

    set.seed(1234)

    wordcloud(ether_text_corpus, max.words = 100, random.order = FALSE)
    head(ether_2, 10)
    write.csv(ether_2, file = "Most Common Eth Tweet Words.csv")`
  
Uses the packages SnowballC, Wordloud, and Tm in R to first clean tweets, create a word text file, and finally based on the text file create a word-cloud. In addition used head to top ten related words related to Ethereum. Finally exported this information to a CSV file to look at. 

`

    setwd("C:/Users/Schonanderl/Downloads/twitter-sentiment-analysis-tutorial-201107-master/twitter-sentiment-analysis-
    tutorial-201107-master/data/opinion-lexicon-English")
    neg = scan("negative-words.txt", what="character", comment.char=";")
    pos = scan("positive-words.txt", what="character", comment.char=";")
    #
    score.sentiment = function(tweets, pos.words, neg.words)
  
    {
  
      require(plyr)
      require(stringr)
  
      scores = laply(tweets, function(tweet, pos.words, neg.words) {
    
    
    
    tweet = gsub('https://','',tweet) # removes https://
    tweet = gsub('http://','',tweet) # removes http://
    tweet=gsub('[^[:graph:]]', ' ',tweet) ## removes graphic characters 
    #like emoticons 
    tweet = gsub('[[:punct:]]', '', tweet) # removes punctuation 
    tweet = gsub('[[:cntrl:]]', '', tweet) # removes control characters
    tweet = gsub('\\d+', '', tweet) # removes numbers
    tweet=str_replace_all(tweet,"[^[:graph:]]", " ") 
    
    tweet = tolower(tweet) # makes all letters lowercase
    
    word.list = str_split(tweet, '\\s+') # splits the tweets by word in a list
    
    words = unlist(word.list) # turns the list into vector
    
    pos.matches = match(words, pos.words) ## returns matching 
    #values for words from list 
    neg.matches = match(words, neg.words)
    
    pos.matches = !is.na(pos.matches) ## converts matching values to true of false
    neg.matches = !is.na(neg.matches)
    
    score = sum(pos.matches) - sum(neg.matches) # true and false are 
    #treated as 1 and 0 so they can be added
    
    return(score)
    
      }, pos.words, neg.words )
  
      scores.df = data.frame(score=scores, text=tweets)
  
      return(scores.df)
  
    }

    tweets = searchTwitter('Ethereum',n=10000)
    Tweets.text = laply(tweets,function(t)t$getText()) # gets text from Tweets

    analysis = score.sentiment(Tweets.text, pos, neg) # calls sentiment function
    hist(analysis$score)#Shows sentiment scores of tweets
    summary(analysis$score) #Looks at the Min, 1stQ,Median, Mean 3rdQ and Max

    hist(analysis$score,col = "black", main = "Score of Tweets",ylab = "Amount of Tweets")
    count(analysis$score)#Shows the specific number for each analysis 
    write.csv(analysis, file = "AnAbsurdAmountofEth.csv") #Extract the Tweet data `

Final portion of project. First cleans up the tweets again, for example removing emoji and exclamation points to make it easier to analyze sentiment. Secondly creates a function via the usage of positive and negative words provided from [AFINN](http://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=6010) to create a score from -5 to 5 being most negative to most positive. Then creates the variable tweets which is made up of 10,000 tweets related to Ethereum, I looked at the score of the tweets, created a histogram, summary to look at several statistics, and created a few charts.

`
    ggplot(data = analysis) + 
  geom_bar(mapping = aes(x = score)) +
  theme_economist()`

Code to make a histogram with ggplot and uses ggtheme to get a economist theme for the plot. 




