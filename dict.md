def main():
    dict1 = {"a":0,
             "b":0,
             "c":0}

    a = 'a1'
    b = 'b1'
    c = 'c1'
    if a.__contains__('a'):
        dict1['a'] = dict1['a'] + 1
    if b.__contains__('b'):
        dict1['b'] = dict1['b'] + 1
    if c.__contains__('c'):
        dict1['c'] = dict1['c'] + 1
    if a.__contains__('a'):
        dict1['a'] = dict1['a'] + 1
    if a.__contains__('a'):
        dict1['a'] = dict1['a'] + 1

    count = 0
    value = ''
    for key in dict1.keys():
        if count < dict1[key]:
            count = dict1[key]
            value = key
    print(count)
    print(value)
main()