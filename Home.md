일단 내 목적(적은 비용으로 좋은 응답을 내주는 LLM을 만드는 것)을 이해하고 그 목적에 관심이 없으면 적당히 추려서 보셈

이 목적에 대해 RAG를 같이 사용하는 게 현 시점 통상의 방법론임
RAG는 LLM에 쿼리(≈프롬프트≈질문)을 넘겨줄 때 내가 구성한 데이터베이스에서 관련 정보를 찾아서 같이 넘겨준다는 컨셉
근데 RAG는 원래 그렇게 나온 기술이 아님, 동작방식이나 원 취지가 궁금하면 이걸 보면 됨 -> Retrieval-Augmented Generation for Large Language Models: A Survey
그럼 RAG를 사용하려 할 때 데이터베이스를 구성해야하는데 효율적으로 RAG에 먹이는 방법이 없을지 생각해보면서
데이터 증류(끓인다의 증류 맞음, 핵심만 추출한다는 컨셉으로)가 궁금하면 원 논문은 이거임 -> Dataset Distillation
RAG를 붙임으로써 LLM을 재학습해야하는 비용에 자유로워졌지만 걔를 효율적으로 사용하는 다른 트랙의 시도도 이해해보면 좋음 -> Efficient Memory Management for Large Language Model Serving with PagedAttention
그럼 RAG 관련 최근 우수 논문이라고 해서 저장해둔건 이거임 -> CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion

고로 내 북마크는 학습(ML) 자체보다는 그 사용임
기술의 용도만 이해하려고 보면 도움 될듯