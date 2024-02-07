import { Component, OnInit } from '@angular/core'; 
import { ActivatedRoute, Router } from '@angular/router'; 
import { SelosService } from '../selos.service'; 
import { Selo } from '../models/selo'; 
import { FormBuilder, FormGroup } from '@angular/forms';

@Component({ 
  selector: 'app-selo-edicao', 
  templateUrl: './selo-edicao.component.html', 
  styleUrls: ['./selo-edicao.component.scss'] }) 
  export class SeloEdicaoComponent 
  
  implements OnInit {
  selo: Selo = { id: 0, nome: '', descricao: '',pontuacaoInicial: 0, pontuacaoFinal: 0 }; 
  seloForm!: FormGroup;

  constructor(private route: ActivatedRoute, private router: Router, private selosService: SelosService, private formBuilder: FormBuilder) { }

  ngOnInit(): void {
    this.seloForm = this.formBuilder.group({ id: [this.selo.id], nome: [this.selo.nome], descricao: [this.selo.descricao], pontuacaoInicial: [this.selo.pontuacaoInicial], pontuacaoFinal: [this.selo.pontuacaoFinal] });

    const id = this.route.snapshot.params['id'];

    this.selosService.getSeloById(id).subscribe((selo) => {
      if(selo != null){
        this.selo = selo;
        this.seloForm.patchValue(selo);
      }      
    });

  }

  salvarEdicao(): void {
    const updatedSelo = { ...this.selo, ...this.seloForm.value }; 
    
    this.selosService.updateSeloMock(updatedSelo).subscribe(() => {
      this.router.navigate(['/lista-selo']);
    });
  }

  voltarParaListagem() 
  { 
    this.router.navigate(['/lista-selo']); 
  }
}