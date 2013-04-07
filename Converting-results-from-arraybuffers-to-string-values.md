```
test6 = function(){
    database.query("select id, name from users order by name", 
        function (err, rs) {
            if (err) {logError(err); return}
            
            // get results using array loop
            for (i=0;i<rs.length;i++) {
                console.log( rs[i].id, ab2str(rs[i].name));
            }
            
            console.log('------------------------------');

            // alternatively, get results using foreach
            rs.forEach(function(row){
                console.log( row.id, ab2str(row.name));
            });
        }
    );
};
```
[converting-between-strings-and-arraybuffers] (http://stackoverflow.com/questions/6965107/converting-between-strings-and-arraybuffers)
```
function ab2str(buf) {
   return String.fromCharCode.apply(null, new Uint16Array(buf));
}
```