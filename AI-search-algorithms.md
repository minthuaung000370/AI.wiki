AI search Algorithms

- Searching ဟာ AI field မွာ ပုစၦာေတြကို ေျဖရွင္းဖို႕ရာအတြက္ အဓိကနည္းလမ္းျဖစ္ပါတယ္။ sudoku, puzzle games, crossword,  အစရွိတဲ့ game ေတြမွာ AI searching algorithms ေတြကို အသံုးျပဳျပီး အေျဖမွန္ကို အျမန္ဆံုး သို႕ optimal အက်ဆံုးရွာေဖြေပးနိုင္ပါတယ္။ robot field ထဲမွာဆိုေတာ့ mobile robots မ်ားရဲ႕ path planning ျပဳလုပ္တဲ့ေနရာမွာ ဒီ algorithms ေတြဟာ အေတာ္ေလးကို အသံုးဝင္လွပါတယ္။ ဒီေနရာမွာ uninformed search strategies နဲ႔
informed search strategies ဆိုျပီး ၂ မ်ိဳး ခြဲျခားထားပါတယ္။ uninformed search strategies မ်ားကို Brute-Force Search Strategies လို႕လည္း ေခၚပါတယ္။ informed search strategies မ်ားကိုေတာ့ Heuristic and Greedy search strategies လုိ႕လည္းေခၚပါတယ္။ 
uninformed search strategies မွာေတာ့ ေအာက္ပါ search algorithms မ်ား ပါဝင္ပါတယ္။
၁) Breadth-First Search
၂) Depth-First Search
၃) Bidirectional Search
၄) Uniform Cost Search 
၅) Iterative Deepening Depth-First Search
informed search strategies မွာေတာ့ ေအာက္ပါ search algorithms မ်ား ပါဝင္ပါတယ္။
၁) A* search
၂) Greedy Best First Search

**Breadth-First Search**
ဒီရဲ႕ algorithms ကေတာ့ root node ျဖစ္တဲ့ starting position ကေန စပါတယ္။ ေနာက္တဆင့္မွာေတာ့ သူမွာ neighbouring nodes ေတြရွိမရွိကို ပထမဦးဆံုးရွာေဖြပါတယ္။ ျပီးေတာ့ neighbouring node ကိုေတြ႕တာ နဲ႕ သူဟာ next level neighbouring nodes သြားပါတယ္။ အေျဖကို မေတြ႕မခ်င္း ဒီ algorithms က tree node တစ္ခုကို generate လုပ္ေနမွာ ျဖစ္ပါတယ္။ first in first out ဆိုတဲ့ FIFO data structure ကို အသံုးျပဳထားပါတယ္။ သူ႕ရဲ႕ pseudo code က ဒီအတိုင္းျဖစ္ပါတယ္။

Breadth-First-Search(Graph, root):
    
    create empty set S
    create empty queue Q      

    add root to S
    Q.enqueue(root)                      

    while Q is not empty:
        current = Q.dequeue()
        if current is the goal:
            return current
        for each node n that is adjacent to current:
            if n is not in S:
                add n to S
                n.parent = current
                Q.enqueue(n) 

ပိုျပီး ရွင္းလင္းေအာင္လို႕ ေအာက္ပါပံုနဲ႕ ထပ္ျပီး ရွင္းပါမယ္။
![](https://www.google.ru/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwjbssP3wYDUAhXCWSwKHSXODhoQjRwIBw&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FBreadth-first_search&psig=AFQjCNFwyDW-KPEfHkFQlHucqQVZaZW_eg&ust=1495439909235679)
ဒီပံုမွာ a က ေန h ကုိ ေရာက္ေအာင္သြားခ်င္တာျဖစ္တယ္။ start node ကေန စတင္လိုက္ပါတယ္။ ေနာက္ျပီး သူ႕မွာ neighbouring nodes ရွိမရွိရွာပါတယ္။ b နဲ႕ C ဆိုတဲ့ negihbouring nodes ေတြကို ေတြ႕ပါတယ္။ ဒီ nodes ေတြက အေျဖ ဟုတ္မဟုတ္ကို အရင္စစ္ပါတယ္။ မဟုတ္ဘူးဆိုတာနဲ႕ အဲ့ဒီ neighbouring node level ကို ဆင္းျပီး ေနာက္ထပ္ neighbouring nodes ေတြ ရွိမရွိ ထပ္စစ္ပါတယ္။ ေနာက္ဆံုး h ဆိုတဲ့ အေျဖကို ေတြ႕တာနဲ႕ ဒီ process ကို ရပ္လိုက္ပါတယ္။ ဒီရဲ႕ algorithms ကို ေအာက္ကပံုအတိုင္း 8 puzzle problem solver ေလး BFS search algorithms အသံုးျပဳျပီး python နဲ႕ program ေလးေရးထားပါတယ္။code ကိုေတာ့ ေအာက္ပါ link မွာ ရယူေလ့လာနိုင္ပါတယ္။

references
1. https://en.wikipedia.org/wiki/Breadth-first_search
2. https://courses.edx.org
