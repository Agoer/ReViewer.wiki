### 1. 魔方问题：取模解法
````
import UIKit

class ViewController: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        self.printRubikCube(with: self.rubikCube(With: 5))
        // Do any additional setup after loading the view.
    }
    
    func rubikCube(With number:Int) -> [[Int]] {
        // 初始化数据
        var array:[[Int]] = [[Int]](repeating: [Int](repeating: 0, count: number), count: number)
        //进行魔方计算
//        1、1放在第一行中间
//
//        2、如果当前放置的元素是N的倍数，则下一个数放在当前位置的正下方
//
//        3、如果不是N的倍数，放置在当前位置的右上角
        
        var x:Int = 0
        var y:Int = number / 2
        for item in 1...number * number {
            array[x][y] = item
            if (item % number != 0) {
                //如果不是 number 的倍数，放在右上方
                x = (x-1+number) % number
                y = (y+1) % number
            } else {
                //如果是 number 的 倍数，放在正下方
                x = (x+1) % number
            }
        }
        return array;
    }
    
    func printRubikCube(with cube:[[Int]]) {
        for array in cube {
            for item in array {
                print("\(item)  ", terminator: "")
            }
             print("\n")
        }
    }


}

````