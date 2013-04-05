test6 = function(){
    database.query("select id, name from users order by name", 
        function (err, rs) {
            if (err) {logError(err); return}
            
            // array loop
            for (i=0;i<rs.length;i++) {
                console.log( rs[i].id, ab2str(rs[i].name));
            }
            
            console.log('------------------------------');

            // foreach
            rs.forEach(function(r){
                console.log( r.id, ab2str(r.name));
            });
        }
    );
};

// http://stackoverflow.com/questions/6965107/converting-between-strings-and-arraybuffers
function ab2str(buf) {
  return String.fromCharCode.apply(null, new Uint16Array(buf));
}
