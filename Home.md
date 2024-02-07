import { Component, OnInit } from '@angular/core';
import { SelosService } from '../selos.service';
import { Selo } from '../models/selo';
import { MatTableDataSource } from '@angular/material/table';
import { Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';

@Component({ selector: 'app-selo-lista', 
            templateUrl: './selos-lista.component.html', 
            styleUrls: ['./selos-lista.component.scss'] 
}) 
export class SelosListaComponent implements OnInit {
  selos: MatTableDataSource<Selo> = new MatTableDataSource<Selo>([]); 
  mostrarFormulario = false;

  displayedColumns: string[] = ['nome', 'descricao', 'pontuacaoInicial', 'pontuacaoFinal', 'acoes']; 

  constructor(private selosService: SelosService, 
              private router: Router, private dialog: MatDialog) { }

 

  ngOnInit(): void { 
    this.selosService.getSelos().subscribe((response) => { 
    
    //if (response.inSuccess) { 
      this.selos = new MatTableDataSource(response); 
      
  //   } else { 
  //     console.error('Falha ao carregar os dados:', response.message);
  //  } }); 
  })};

  toggleFormulario(): void { 
    this.router.navigate(['novo-selo/']); 
  }

  editarSelo(seloId: number) { 
    this.router.navigate([`editar-selo/${seloId}`]); 
  }

  excluirSelo(selo: Selo) {
    this.selosService.deleteSelo(selo.id).subscribe(() => {
      this.selos.data = this.selos.data.filter(item => item.id !== selo.id);
    });
  }
}