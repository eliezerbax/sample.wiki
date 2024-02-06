 ngOnInit(): void { this.selosService.getSelos().subscribe((response) => { 
    if (response.inSuccess) { 
      this.selos = new MatTableDataSource(response.data); 
    } else { 
      console.error('Falha ao carregar os dados:', response.message);
   } }); }


any
Property 'data' does not exist on type 'any[]'.ts(2339)
No quick fixes available