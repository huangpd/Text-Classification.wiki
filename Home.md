Welcome to the Text-Classification wiki!
在文本向量化的地方可以加载自定义词典和停用词
import os
UserDictPath = os.path.join('../file','negative.txt') #自定义词典路径
stopDictPath = os.path.join('../file','stopword.txt') #停用词典路径
jieba.load_userdict(UserDictPath)                  #加载自定义词典
jieba.analyse.set_stop_words(stopDictPath)         #加载停用词


if test_data == None:
    #train_data = [[word for word in jieba.lcut(sample) if word != ' '] for sample in train_data]
    train_data = [[word for word in jieba.analyse.extract_tags(sample) if word != ' '] for sample in train_data]
    model = word2vec.Word2Vec(train_data, size=size, window=window, min_count=min_count)
    train_data = [[model[word] for word in sample] for sample in train_data]
    return train_data
