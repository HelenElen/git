## Задание: Git

Выполните действия из таблицы ниже. Картинка является просто визуализацией коммитов для более легкого выполнения задания.

- Желательно для выполнения задания пользоваться только консолью, не прибегая к помощи ui инструментов.
- Не удаляйте ветки после выполнения задания.
- Не используйте fast-forward.

![git.png](assets/git.png)

<table>
  <tr>
    <th>Действия</th>
    <th>Название коммита</th>
    <th>Ветка</th>
    <th>Тип</th>
    <th>Контент в index.js</th>
  </tr>
  <tr>
    <td>Создайте index.js</td>
    <td>A: add index.js</td>
    <td>master</td>
    <td>commit</td>
    <td></td>
  </tr>
  <tr>
    <td>Создайте ветку develop, добавьте комментарий в index.js</td>
    <td>B: add comment</td>
    <td>develop</td>
    <td>commit</td>
    <td><pre><code>
// Bug count 0
    </code></pre></td>
  </tr>
  <tr>
    <td>Создайте ветку feature1, добавьте константу <code>a</code> в index.js<br/> и комментарий</td>
    <td>C: add variable a and comment</td>
    <td>feature1</td>
    <td>commit</td>
    <td><pre><code>
// Bug count 1
const a = 1;
    </code></pre></td>
  </tr>
  <tr>
    <td>Смержите ветку feature1 в ветку develop</td>
    <td>D: merge branch ‘feature1’ into ‘develop’</td>
    <td>develop</td>
    <td>merge commit</td>
    <td><pre><code>
// Bug count 1
const a = 1;
    </code></pre></td>
  </tr>
  <tr>
    <td>Добавьте <code>console.log</code> в index.js</td>
    <td>E: add console.log</td>
    <td>develop</td>
    <td>commit</td>
    <td><pre><code>
// Bug count 1
const a = 1;
console.log(a);
    </code></pre></td>
  </tr>
  <tr>
    <td>Создайте ветку feature2, измените переменную <code>a</code> в index.js<br/> и комментарий</td>
    <td>F: change variable a</td>
    <td>feature2</td>
    <td>commit</td>
    <td><pre><code>
// Bug count 2
const a = 2;
console.log(a);
    </code></pre></td>
  </tr>
  <tr>
    <td>Измените комментарий</td>
    <td>G: fix bug</td>
    <td>develop</td>
    <td>commit</td>
    <td><pre><code>
// Bug count 0
const a = 1;
console.log(a);
    </code></pre></td>
  </tr>
  <tr>
    <td>Проведите ребейз коммита F на коммит G,<br/> решите конфликты слияния (чтобы счетчик багов стал равен 1)</td>
    <td>F1: rebase ‘feature2’</td>
    <td>feature2</td>
    <td>rebase commit</td>
    <td><pre><code>
// Bug count 1
const a = 2;
console.log(a);
    </code></pre></td>
  </tr>
  <tr>
    <td>Смержите ветку feature2 в ветку develop</td>
    <td>H: merge branch ‘feature2’ into ‘develop’</td>
    <td>develop</td>
    <td>merge commit</td>
    <td><pre><code>
// Bug count 1
const a = 2;
console.log(a);
    </code></pre></td>
  </tr>
  <tr>
    <td>Измените комментарий</td>
    <td>I: fix bug</td>
    <td>develop</td>
    <td>commit</td>
    <td><pre><code>
// Bug count 0
const a = 2;
console.log(a);
   </code></pre></td>
  </tr>
  <tr>
    <td>Смержите ветку develop в ветку master</td>
    <td>J: merge branch ‘develop’ into ‘master’</td>
    <td>master</td>
    <td>merge commit</td>
    <td><pre><code>
// Bug count 0
const a = 2;
console.log(a);
    </code></pre></td>
  </tr>
</table>

В итоге при вводе команды `git log --oneline --graph` график коммитов от `A` до `J` должен выглядеть следующим образом:

```
*   c18f926 J: Merge branch ‘develop’ into ‘master’
|\  
| * d125804 (develop) I: fix bug
| *   b7efda6 H: Merge branch ‘feature2’ into ‘develop’
| |\  
| | * 62ddc47 (feature2) F1: rebase ‘feature2’
| |/  
| * cb5c8b3 G: fix bug
| * 71ba308 E: add console.log
| *   8d162e8 D: Merge branch ‘feature1’ into ‘develop’
| |\  
| | * 4f178ac (feature1) C: add variable a and comment
| |/  
| * 01d501d B: add comment
|/  
* 6d550a8 A: add index.js
```