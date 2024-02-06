ngOnInit(): void {
  this.selosService.getSelos().subscribe((response) => {
    if (response.inSuccess) {
      this.selos = new MatTableDataSource(response.data);
    } else {
      console.error('Falha ao carregar os dados:', response.message);
      // Tratar a falha ao carregar os dados
    }
  });
}
