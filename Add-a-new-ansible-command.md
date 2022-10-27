## How to add a new command?
To add a new command: 
1. Create a new js file in the "command" folder, by copying an existing file (e.g., `Apt.js`):   
```javascript 
import * as u from '../Utils'


const ansibleString = (pattern, basePath) => {
return `
- name: find ${pattern} in ${basePath}
  ansible.builtin.find:
    paths: ${basePath}
    file_type: file
    #file_type: directory
    use_regex: yes
    recurse: yes
    patterns:
      - '^${pattern}$'
    register: output
`
}

export function is(command) {
    return u.isCommand(command, "find") 

}

export function to(command) {
    var cmdArr = u.arrayWithoutCommand(u.splitLine(command))
    // Remove -zxvf
    cmdArr = cmdArr.filter((value, index, arr) => value !== "-name")
    let base = cmdArr[0]
    let pattern = cmdArr[1]

    // Join all the elements in the string
    return ansibleString(pattern, base)

}
```javascript
2. Import the command in the `Parser.js`:   
```javascript
import * as find from './Find'
``` 

3. Add in the `parse()` function located in the `Parser.js` the following line:  
```javascript 
    if (!toCmd)
        toCmd = find.is(command) ? find.to : null;
```  

