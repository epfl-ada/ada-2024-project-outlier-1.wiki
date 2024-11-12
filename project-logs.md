# 02.11:
## Julia: 
### Current goal: evaluate the feasibility of our point 3 (i.e. collecting new data on 2024 using LLMs). Have to check if LLMs can have a ""human"" behaviour.
Tasks done:
- found the paths the most played in Wikispeedia ✔️
- wrote some ideas of prompts ✔️
- tried really hard to find a framework that automatize requests to LLMs ❎

Pbs encountered:
- struggle to download LLM on my machine: quickly reach the limits of my RAM
- don't manage to execute the LLM on my machine once download: docker container which fails

# 04.11:
## Julia: 
### Current goal: evaluate the feasibility of our point 3 (i.e. collecting new data on 2024 using LLMs). Have to check if LLMs can have a ""human"" behaviour.
#### Intermediate goal: make work those bloody LLMs locally
Tasks done:
- achieve several bluescreens ✔️
- tried other methods than transformers to dw models --> fail ❎
- downloaded smaller models ✔️ ahahah in fact no :negative_squared_cross_mark: 
- still trying to make it run locally ❎
- trying to make google collab suffer instead of my machine: not enough RAM :negative_squared_cross_mark: 
- trying to make noto suffer instead of my machine: works! :heavy_check_mark: -> could dw gpt2 and Mistral 7B instruct v0.3
- ran gpt2 locally (still running atm)

Pbs solved :heavy_check_mark::
- made my GPU work (or not, I don't really know)
- found a method to host on a localhost websocket using lmql.serve function -> don't need docker
- find out that if I close everything but codium on my PC, I can dw relatively large models :heavy_check_mark: 

Pbs encountered:
- take ages to run my code, don't know why yet. Just hope it's not because of my small question to the LLM. Answer when he'll be done


# 05.11:
## Julia: 
### Current goal: evaluate the feasibility of our point 3 (i.e. collecting new data on 2024 using LLMs). Have to check if LLMs can have a ""human"" behaviour.
#### Intermediate goal: make work those bloody LLMs locally :heavy_check_mark: 
Tasks done:
- run the code of Jan: it works! :heavy_check_mark: 

Pbs solved :heavy_check_mark::
- no need to use lqml



# 08/09/10.11:
## Julia: 
### Current goal: evaluate the feasibility of our point 3 (i.e. collecting new data on 2024 using LLMs). Have to check if LLMs can have a ""human"" behaviour.
#### Intermediate goal: make work cuda :heavy_check_mark: 
#### Intermediate goal: make play the LLMs on selected games :negative_squared_cross_mark:
 
Tasks done:
- managed to charge the model on my GPU (at least what fits in) :heavy_check_mark: 
- launch LLMs games :heavy_check_mark:  

Pbs solved :heavy_check_mark::
- cuda works

Pbs encountered:
- take ages to run my code, because the model is too big to fully fit on my GPU, so runs half on my CPU: no solution to that :negative_squared_cross_mark: 
- killed the task by mistake after 40h of run, no save :negative_squared_cross_mark: 

# 11.11:
## Team meeting:
- Ju does part. 1
- E and G on part. 2 (already well advanced) 
- A part. 3
- Jan on LLMs

# 12.11
## Julia
### Goal: part. 1
### intermediate goal: analyse categories of articles

Tasks done:
- cleaned the cat. because many articles belong to several cat. :heavy_check_mark: 
- tried to plot the Sankey diag.

Pbs encountered:
- my computer doesn't like the Sankey diag. :negative_squared_cross_mark: --> see doc online